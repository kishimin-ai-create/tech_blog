# asyncioの時計だけを進めて、30秒の期限と1秒の間隔を待たずにテストする

## 結論

`tech-blog-wordcloud`の記事取得は、「1件の要求は応答の最後まで含めて30秒で打ち切る」「同じ媒体への要求は開始から1秒以上空ける」と決めている。この2つを、asyncioのイベントループの時計だけを自前の`selectors.DefaultSelector`で進めるテスト用ループで確かめた。待つ必要が無くなり、テスト対象のコードは差し替えていない。

作る過程で、次の3点に気づいた。

- httpxの`timeout`は応答全体の期限ではない。ゆっくり届く応答は、`timeout`より長くかかっても成功する（手元で3.08秒、後述）。応答全体の期限は`asyncio.timeout`で別に掛ける。
- Windowsでは、asyncioが「期限内」とみなす時計の分解能が約15.6ミリ秒ある。時計を進めるテストでは、この分解能を小さくしないと、1秒の間隔が正しく守られていても早く終わったように見える。
- 時計を進めるループは、終わらない繰り返しをそのまま走らせ続ける。上限を決めて、ハングを失敗に変える必要がある。

この内容は、PR #16（Issue #4の記事の取得と本文の抽出）の作業ブランチのコードに基づく。PR #16は、この記事の執筆時点（2026-12-19）でマージされていない。

## 背景

`docs/design.md`の4.1は、Qiitaは1時間に60回まで、Zennは非公式APIであるため、要求の間隔を1秒以上空けると決めている。Zennは本文を1本ずつ取るので、300本なら約5分かかる。1件の要求の期限は30秒である。

これをテストで確かめるとき、実時間で待つと1ケースごとに数十秒かかる。期限を変える設定を本番コードへ足す案もあるが、設計書は「時間を変える設定は作らない」としている。そこで、待ち時間と期限を測る時計を、本番コードではイベントループの`loop.time()`だけにし、テストではそのループの時計を進めることにした。

## 本番側の前提

`media_http.py`の`PacedClient`は、待ち時間も期限も`asyncio`の機能だけで測る。

```python
async def _wait_for_the_interval(self) -> None:
    loop = asyncio.get_running_loop()
    if self._next_start is not None:
        await asyncio.sleep(self._next_start - loop.time())
    self._next_start = loop.time() + _INTERVAL
```

`time.sleep`や`time.monotonic`を直接使うと、テスト用ループの時計が効かない。この前提をコードの規則として守る。

## 1. httpxの`timeout`は応答全体の期限ではない

最初に、期限の掛け方を確かめた。`httpx.AsyncClient(timeout=1.0)`は、接続・読み取り・書き込み・プール待ちのそれぞれに期限を掛ける。応答の本文が少しずつ届き続ける限り、1回の読み取りは期限に達しない。

手元で、次の条件で確かめた。

- 環境: Windows、Python 3.12.4、httpx 0.28.1（プロジェクトのロックファイルは0.29.0で、この確認は0.29.0では再実行していない）
- サーバー: 手元のasyncioサーバー。`Content-Length: 6`を返し、本文を1バイトずつ0.5秒おきに6回送る

```python
async with httpx.AsyncClient(timeout=1.0) as c:
    r = await c.get(url)   # 3.08 s で 200、6 バイトを受け取った
```

結果は、`timeout=1.0`なのに3.08秒かかり、ステータス200で完了した。したがって、設計の「応答の最後まで含めて30秒」は、httpxの設定だけでは満たせない。実装は`asyncio.timeout(30)`で、要求を送ってから本文を読み終えるまでを囲んでいる（`media_http.py`のコメントも、クライアントの期限は待ちごとに適用されると書く）。

`asyncio.timeout`が本文の遅延まで切ることは、次の2つで確認した。

- 受け入れテスト（`acceptance/test_fetch_articles_medium.py`）の`trickling-for-31-seconds`は、10秒無応答の後に21秒かけて本文が届く応答で、要求の5か所すべてで失敗として扱われて通る。対照の`trickling-for-29-seconds`（10秒＋19秒）は成功する。どちらも手元とPR #16のCIで成功した。
- 独立した試作で、1秒ごとに本文を送り続ける応答（httpxの`MockTransport`）を`asyncio.timeout(30)`で囲み、時計を進めるループで実行した。ループの時計でちょうど30.0秒で`TimeoutError`になった（httpx 0.29.0、プロジェクトのロックと同じ版で、2026-12-19に実行）。応答の先頭が31秒届かない場合も、同じく30.0秒で切れた。

実ソケットでも確認した。PR #16の`PacedClient`をそのまま使い、期限だけ2秒に縮めて、手元のasyncioサーバーへ接続した（httpx 0.29.0、Python 3.13、Windows）。無応答、`Content-Length`つきで0.5秒ごとに届く本文、chunkedで届く本文は、どれも5回ずつ約2.0秒で`TimeoutError`になり、媒体の失敗（`MediaFailedError`）として扱われた。本文の途中でサーバーが切断した場合は`RemoteProtocolError`になり、同じく`MediaFailedError`になった。`CancelledError`が外へ抜けることは一度も無かった。

前の節の実験では、素の`httpx.AsyncClient`を`asyncio.timeout(1.0)`で囲んだときに`CancelledError`が抜けたが、この実装では再現しなかった。

## 2. 時計を進めるループ

`asyncio.SelectorEventLoop`は、次のタイマーまでの待ち時間を`selector.select(timeout)`へ渡す。この`select`を差し替え、待つ代わりに時計を`timeout`だけ進めて、すぐ戻る。

`analysis/tests/fast_forward_clock.py`の要点を示す。

```python
START = 1000.0
CLOCK_RESOLUTION = 1e-9
LONGEST_RUN = 3600.0

class _JumpingSelector(selectors.DefaultSelector):
    def __init__(self) -> None:
        super().__init__()
        self.now = START

    def select(self, timeout=None):
        ready = super().select(0)
        if ready:
            return ready
        if timeout is None:
            raise NeverFinishedError("the program waits for something that never happens")
        self.now += max(timeout, 0)
        if self.now > START + LONGEST_RUN:
            raise NeverFinishedError(f"still running after {LONGEST_RUN} s of the loop's time")
        return ready

class _JumpingLoop(asyncio.SelectorEventLoop):
    def __init__(self) -> None:
        self._jumping = _JumpingSelector()
        super().__init__(self._jumping)
        self._clock_resolution = CLOCK_RESOLUTION

    def time(self) -> float:
        return self._jumping.now

def run_fast_forward(program):
    with asyncio.Runner(loop_factory=_JumpingLoop) as runner:
        return runner.run(program)
```

設計上の判断は次の3つである。

- 開始時刻を0にしない。実機の単調時計も、プログラムの開始時に0ではない。`START = 1000.0`にした。
- すぐ実行できる処理（ソケットの準備完了など）があれば、時計を進めずにそれを返す。時計が進むのは、何もすることが無く待つだけのときだけである。
- 待ち先が無い（`timeout is None`）場合は、`NeverFinishedError`を投げる。タイマーが無いまま何かを待つプログラムは、永久に止まるからである。

## 3. Windowsの時計の分解能で、1秒の間隔が崩れる

asyncioは、`loop._clock_resolution`の範囲内に期限が来ているタイマーを、まとめて実行する。この値は、`time.get_clock_info("monotonic").resolution`から決まる。この環境（Windows）で確かめると、次の値だった。

```text
namespace(implementation='GetTickCount64()', monotonic=True, adjustable=False, resolution=0.015625)
asyncio.new_event_loop()._clock_resolution -> 0.015625
```

約15.6ミリ秒である。時計を進めるループで、これが残っていると何が起きるか、独立した小さなスクリプトで確かめた。同じ瞬間に1.0秒と1.01秒のタイマーを置き、それぞれが終わった時点のループ時刻を比べた。

| `_clock_resolution` | 1.0秒のタイマー | 1.01秒のタイマー |
| --- | --- | --- |
| 既定（0.015625） | 1.0 | 1.0 |
| 1e-9 | 1.0 | 1.01 |

既定の分解能では、1.01秒のタイマーが1.0秒の時点で一緒に実行された。1秒の間隔を測るテストでは、「前の要求の開始から1秒空いたか」を判定する際に、実際には0.99秒しか空いていない処理が合格してしまう余地がある。実際のテストでこの見落としが起きたわけではなく、これは分解能を小さくした理由の説明である。そのため`CLOCK_RESOLUTION = 1e-9`にして、時計の進みを正確に保つ。

## 4. 終わらない繰り返しを失敗に変える

時計を進めるループは、待たないので、終わらない繰り返しをCPUが許す限り回す。たとえば、Zennの一覧が同じページを返し続けて`next_page`が進まない退行があると、テストは止まらず、CIはジョブの上限まで原因を示さずに待つ。

コードレビュー（`review4-tests.md`のTR-004）が、この点を指摘した。受け入れテスト側の時計には3600秒の上限があるのに、`analysis/tests`側の時計には無かった。これを受けて、コミット`83b22b0`で同じ上限を足した。

- `LONGEST_RUN = 3600.0`。ループの時間が1時間を超えたら`NeverFinishedError`を投げる
- 正当な最長の取得は、Zenn 300本を1秒おきに取る約5分である。1時間はその12倍で、正常なテストには届かない

追加したテストは3つで、`test_fast_forward_clock_small.py`にある。

- 毎秒、次の1秒を待ち続けるプログラムは、`still running`で失敗する
- `LONGEST_RUN - 1`秒待って終わるプログラムは止められない
- 何も起こさないイベントを待つプログラムは、`never happens`で失敗する

コミットメッセージには、上限のテストは実装と同時に書いたため、赤い状態は見ていないとある。この記事も、その状態以上のことを主張しない。

受け入れテスト側の時計（`acceptance/fast_forward_loop.py`）には、別の違いがある。`timeout is None`のとき、すぐ失敗せず、実時間で最大2秒（`STUCK_AFTER`）だけ待ってから失敗する。ワーカースレッドが後でループを起こす場合を許すためである。単体テスト側は、そうした場合を持たないので、すぐ失敗する。

## 検証

次のことは、観測したか、コードとコミットから確認した。

- 手元の確認: httpx 0.28.1で、`timeout=1.0`のクライアントが3.08秒かかる応答を成功として受け取った（前述の条件）
- 手元の確認: この環境のasyncioの`_clock_resolution`が0.015625で、既定のままだと1.01秒のタイマーが1.0秒の時点で実行された
- コード・コミットの確認: 時計の上限とそのテスト（`83b22b0`）。作業ブランチ（コミット`4099b56`）の`analysis/tests`は871件が通り、8件が（シンボリックリンクが使えないため）スキップだった。この件数は再実行して一致を確かめた。PR #16のCIは8ジョブすべて成功し、変更したモジュールのミューテーションスコアは96.0%だった

## 制約と未確認事項

- PR #16は、この記事の執筆時点（2026-12-19）でマージされていない。本番で動いている機能の記事ではない。
- 実ソケットの確認は、手元のローカルサーバー1種類（Windows）に対するもので、実際のQiita・Zennに対しては行っていない。
- 時計を進める方法は、時計の読み取りが`loop.time()`だけの本番コードに限って成り立つ。サードパーティのコードが`time.monotonic()`を直接呼ぶ場合、そのコードの待ちは進まない。
- 実時間で待った場合との結果の一致は、全ケースでは確認していない。
- 他のOS（Linux）の分解能は、ここでは測っていない。
