# 直接起動するワークフローのOIDCトークンは`job_workflow_ref`ではなく`workflow_ref`で検証する

## 結論

`schedule`と`workflow_dispatch`で直接起動するGitHub Actionsのワークフローが、Workerへ送るOIDCトークンを検証するときは、「どのワークフローか」の確認に`workflow_ref`を使う設計にした。最初は`job_workflow_ref`と書いていたが、GitHubの文書では再利用ワークフローを使うジョブ向けの値と定義されている。直接起動のワークフローでこの値を必須にすると、正規のトークンまで拒否するおそれがあった。修正は設計書の1行で、コミットは`a0d989a`である。

この記事は設計書の修正であり、実際のOIDCトークンで`workflow_ref`と`job_workflow_ref`の中身を確かめてはいない。根拠はGitHubの公式文書の定義と、PRレビューの指摘である。

## 背景

`tech-blog-wordcloud`は、解析をGitHub Actionsで動かし、結果をCloudflare Workerの内部APIへ送る。APIトークンや共有シークレットを置かない方針で、ActionsがGitHubのOIDCトークンをBearerとして送り、Workerが署名・`iss`・`aud`・期限・`repository`と、どのワークフローから来たかを確かめる設計である（PR #12、要件定義書と設計書のPR）。

## 問題

設計書の内部APIの検証項目は、最初は「`job_workflow_ref`が`main`の`analyze.yml`であること」だった。`analyze.yml`は5分ごとの`schedule`と`workflow_dispatch`で直接起動する。再利用ワークフロー（`workflow_call`）として呼ばれるわけではない。

Codexのレビューが、この点をP2として指摘した。

## 確認した事実

2026-12-19に、GitHubのOIDCの参照文書（`docs.github.com`の`oidc`のクレーム一覧）を読んだ。

| クレーム | 文書の定義（要約） |
| --- | --- |
| `job_workflow_ref` | 再利用ワークフローを使うジョブで、再利用ワークフローへのref path |
| `workflow_ref` | ワークフローへのref path。例は`octocat/hello-world/.github/workflows/my-workflow.yml@refs/heads/my_branch`の形 |

## 判断

事実からの推論として、`job_workflow_ref`は直接起動のワークフローでは意味のある値を持たない可能性がある。値が空、または期待と違う場合、設計どおりに実装すると、正規の解析の結果登録が401になる。文書が`job_workflow_ref`を再利用ワークフロー向けと定義している以上、直接起動のワークフローには定義どおりの`workflow_ref`を使うのが安全だと判断した。

設計書は次の形に直した。

```text
workflow_ref = kishimin/tech-blog-wordcloud/.github/workflows/analyze.yml@refs/heads/main
```

`repository`の確認と合わせて、「このリポジトリの`main`にある`analyze.yml`から来たトークンだけを通す」という条件になる。同じクレーム名を書いていたIssue #3の受け入れ条件（OIDCトークンの4つのクレームの確認）も、`job_workflow_ref`から`workflow_ref`に合わせた。

## 採用しなかった案

レビューは、もう一つの案として「解析ジョブを再利用ワークフローにして`job_workflow_ref`を使う」ことも挙げていた。ワークフローを分け直す必要があり、検証のためだけに構成を変える理由がないため、採らなかった。

## 検証と制約

- 実際のOIDCトークンをデコードして、`workflow_ref`の値が上の形になることは確認していない。実装のIssue（#3）で、テストと実トークンの両方で確かめる必要がある。
- 設計は`@refs/heads/main`まで比較するので、`main`以外のrefから起動した場合は拒否される想定である。この動作は実装で検証していない。
- この変更は文書だけで、コードのテストはない。

## 学び

- ワークフローを識別するクレームは、起動の仕方（直接か、再利用か）に合うものを選ぶ。名前が似ていても、定義が違う。
- 検証の条件は、正規のトークンを通すことと、他を拒否することの両方が必要である。後者だけを考えると、設計が正規の要求まで止める。
- 実装前の設計の段階でも、公式文書の定義に照らして条件の対象を確かめると、手戻りを小さくできる。

確認日: 2026-12-19
