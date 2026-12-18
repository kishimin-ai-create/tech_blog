# mutmutの変異体が単体テストの偽スコアを本物のジョブサマリーへ書いた

## 結論

`tech-blog-wordcloud`の週次ミューテーション用スクリプトで、mutmutが生成した変異体が、単体テスト用の架空のスコアをGitHub Actionsの本物のジョブサマリーへ書き込んだ。原因は、環境変数の取得元を選ぶ`environ is None`の判定が変異対象になることである。対策として、全テストに`autouse`のfixtureを置き、`GITHUB_STEP_SUMMARY`と`LABELS`を消した。同時に、Stryker設定ファイルの渡し方が誤っていた点も直した。

なお、対象のPR #14は、この記事の執筆時点でマージしていない。以下の「CIの結果」は、依頼元から受け取った観測であり、筆者がこの記事のために再実行したものではない。

## 発生した問題

### 症状

依頼元の報告では、1回目のCIで受け入れテスト(AT)が2件失敗し、ジョブサマリーに`Python: 10.0%`のような、単体テストのフィクスチャの値が出ていた。実際のスコアではない。

### 発生条件

- 対象: `analysis/src/tech_blog_wordcloud/ci/mutation_weekly.py`の`main`
- 環境: GitHub Actionsの週次ミューテーションjob（mutmutとStryker）
- 前提: `main`は`environ: Mapping[str, str] | None = None`を受け取り、`None`のときだけ`os.environ`を使う

### 影響

- サマリーに偽の数値が混ざり、本物の結果と区別できない。
- 偽の値が、Strykerの手順が失敗していた事実を隠した（コミット`0f72c0d`の説明）。

## 調査

### 仮説1: Strykerの手順が失敗している

コミット`0040bfe`の説明では、週次ワークフローがStrykerの手順で止まり、スコアの報告もIssue作成もできなかった。`web/package.json`の`mutation:weekly`が`stryker run --configFile stryker.weekly.config.json`になっていたためである。Strykerでは設定ファイルを位置引数として渡すため、`stryker run stryker.weekly.config.json`へ直した。これは確認できた原因であり、偽スコアの直接の原因とは別である。

### 仮説2: 変異体が環境の選択を反転させる

`main`は次の形である。

```python
environment = os.environ if environ is None else environ
...
if "GITHUB_STEP_SUMMARY" in environment:
    with Path(environment["GITHUB_STEP_SUMMARY"]).open("a", encoding="utf-8") as stream:
        stream.write(text)
```

テストは架空の`environ`を渡す。ここで`is None`が`is not None`に変異すると、テストが渡した`environ`は無視され、実環境の`os.environ`が使われる。CI上の`os.environ`には本物の`GITHUB_STEP_SUMMARY`があるため、フィクスチャのスコアがそのファイルへ追記される。以上はコードと、コミット`0f72c0d`の説明（変異体が偽の値を書いた）から導いた。個々の変異体の内容をmutmutの出力で確認したわけではない（INFERENCE）。

## 原因

テストが「架空の環境を渡す」ことだけで実環境から隔離されていた。mutmutは、その渡された環境を優先する行そのものを変異させる。変異体は、テストの前提を壊す方向に動くため、隔離は呼び出し側の引数に頼れない。

## 解決方法

1. テストを先に書いた（`0f72c0d`）。変数が見えている状態を失敗にする。

   ```python
   @pytest.mark.parametrize("name", ["GITHUB_STEP_SUMMARY", "LABELS"])
   def test_the_variables_of_the_job_are_out_of_reach(name: str) -> None:
       visible = name in os.environ
       assert not visible
   ```

   `visible`を別に求めるのは、assertが失敗したときにpytestが環境全体を表示しないようにするためである。

2. `analysis/tests/conftest.py`に`autouse`のfixtureを置いた（`c6d4648`）。

   ```python
   @pytest.fixture(autouse=True)
   def apart_from_the_ci_job(monkeypatch: pytest.MonkeyPatch) -> None:
       for name in ("GITHUB_STEP_SUMMARY", "LABELS"):
           monkeypatch.delenv(name, raising=False)
   ```

   個々の変異体を予測して殺すのではなく、全テストで該当の変数を消す。そうすれば`os.environ`へ切り替わる変異体も、書き込む先を持たない。

## 動作確認

CIの結果として、依頼元から「修正後のCIは8ジョブ成功」と受け取った。この記事の執筆では、テストもCIも再実行していない。修正後に偽スコアが出なくなったことの直接の確認（サマリーの目視）は、筆者は行っていない。

## 再発防止

- 実施済み: 環境変数をテストから隔離する`autouse`のfixtureと、隔離を要求するテスト。
- 提案（未実施）: 実環境の値を引数で上書きする設計は、mutmutのような変異テストと相性が悪い。他の`environ`引数を持つ関数（`acceptance_lock.py`、`bun_cache.py`）も同じ形をしているが、今回の偽スコアは`mutation_weekly.py`でのみ観測された。

## まとめ

- 症状: 週次ジョブのサマリーに単体テストの偽スコアが出た。
- 原因: `environ is None`の判定が変異し、実環境へ書き込めた。推測を含む。
- 解決: `autouse`のfixtureで変数を消し、隔離を要求するテストを足した。Stryker設定は位置引数に直した。
- 制約: PR #14は未マージで、Codexのレビュー中。必須チェックの登録もオーナー待ち。
