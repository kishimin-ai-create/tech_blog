# Strykerの`--mutate`は設定ファイルの除外ごと置き換えるので、変更ファイルを渡す前にテストを除く

## 結論

`tech-blog-wordcloud`のPR用ミューテーション検査は、変更した`web/**/src`のファイルだけをStrykerの`--mutate`へ渡す。コマンドラインの`--mutate`は、設定ファイルの`mutate`を補うのではなく丸ごと置き換える。そのため、設定ファイルにあった「テストを除く」指定が効かなくなる。この対策として、ファイル一覧を作るPythonコード側でテストファイル（`.test`・`.spec`）を先に除いた（コミット`0040bfe`）。

この記事が確認できたのは、設計書とコミット説明にある意図、公式文書の仕様、実装とそのunit testである。Strykerを実際に走らせて、テストが変異するところは観測していない。

## 背景

PR #14は、変更したファイルだけをミューテーション検査する`mutation-typescript`ジョブを持つ。`ci-pull-request.yml`は、変更ファイルの一覧を作り、次のように渡す。

```sh
[ ! -s changed-web-sources.txt ] || bun run --cwd web mutation --mutate "$(cat changed-web-sources.txt)"
```

`web/stryker.config.json`は、次のようにテストを除く。

```json
"mutate": ["*/src/**/*.{ts,tsx}", "!*/src/**/*.{test,spec}.{ts,tsx}"]
```

## 問題

Stryker JSの公式文書には、コマンドラインのオプションは設定ファイルの同じ項目を「completely replace（補うのではなく置き換える）」するとある。したがって`--mutate`を渡すと、上の`!`で始まる除外パターンは適用されない。渡した一覧の中にテストファイルがあれば、それが変異の対象になる。

コミット`0040bfe`の説明は、テストを変異させると「測る対象のコードが違う」ものになり、テストだけを足したPRを失敗させうる、と述べている。これは起こりうる害の説明であり、実際にCIでそうなったという記録は確認できなかった。

## 方針

選択肢は次の2つだった。このうち、実際にコミットや設計書で検討された形跡があるのは採用案だけである。比較表は作らない。

- 採用: 一覧を作る側（`analysis/src/tech_blog_wordcloud/ci/changes.py`）で、`.test`・`.spec`を含むファイルを除く。
- 検討の記録がない案: `--mutate`の値に`!`の除外パターンを足す。公式文書には、この形が使えるとある。ただし、このリポジトリでそうしなかった理由は確認できていない。

## 実装

`stryker_targets`が、`web/<パッケージ>/src`配下の`.ts`・`.tsx`だけを残し、拡張子の直前の部分が`.test`か`.spec`のファイルを落とす。

```python
TEST_MARKERS = frozenset({".test", ".spec"})
...
        and path.suffix in TYPESCRIPT_SUFFIXES
        and TEST_MARKERS.isdisjoint(path.suffixes[-2:-1])
```

関数のdocstringには、理由として「`--mutate`は設定ファイルの除外を置き換える」と書いてある。設計書は、7.2に同じ理由を足し（`9ecac62`）、7.1では「ソースの隣に置いたテストは、測る対象のコードではないので範囲に含めない」と範囲を明記した。受け入れ条件が、スコアの範囲を設計書から取るためである。

`test_web_files_that_are_not_package_sources_are_not_mutated`が、`web/app/src/word-color.small.test.ts`や`word-swatch.spec.tsx`が一覧に入らないことを確認する。

## 検証

- PRのコメントによれば、最終コミット`c6d4648`で8ジョブがすべて成功した。`mutation-typescript`もその1つである。
- 公式文書の記述は、Context7経由でStryker JSの文書を読んで確認した。
- 筆者は、Strykerを実行していない。テストを含む一覧を渡したときの挙動は、文書からの推論である。

## 制約と注意

- 現在のリポジトリのテストは`web/app/tests/`にあり、`*/src/**`に一致しない。そのため、`.test`・`.spec`の除外は、いまは実ファイルでは使われない。ソースの隣にテストを置く将来の構成への備えである。
- 週次実行は`--mutate`を使わず、設定ファイルをそのまま使う（`stryker run stryker.weekly.config.json`）ので、この問題の対象外である。
- 同じ`0040bfe`は、週次実行のStryker引数の誤りも直している。その経緯は[mutmutの変異体が単体テストの偽スコアを本物のジョブサマリーへ書いた](./244-mutmut-mutant-wrote-fake-scores-to-job-summary.md)にある。

## 学び

- ツールのCLIオプションが、設定ファイルの値を補うのか置き換えるのかは、文書で確認する。置き換えるなら、設定ファイルに書いた除外は、CLIで絞るたびに自分で再現する必要がある。
- 除外の規則が設定ファイルとスクリプトの2か所に分かれると、片方だけ変わる。このPRでは、理由をdocstringと設計書に書き、unit testで固定した。

確認日: 2026-12-19
