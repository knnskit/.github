# .github

knnskit のリポジトリで使う、既定の Issue のフォームと PR のテンプレートです。自分の `.github/ISSUE_TEMPLATE` や PR のテンプレートを持たないリポジトリで、既定として使われます（GitHub の仕様）。

| ファイル | 中身 |
|---|---|
| `.github/ISSUE_TEMPLATE/10-impl.yml` | `[IMPL]` 実装 |
| `.github/ISSUE_TEMPLATE/20-exp.yml` | `[EXP]` 実験 |
| `.github/ISSUE_TEMPLATE/30-spike.yml` | `[SPIKE]` 調査・試作 |
| `.github/ISSUE_TEMPLATE/40-bug.yml` | `[BUG]` 不具合 |
| `.github/ISSUE_TEMPLATE/50-docs.yml` | `[DOCS]` 文書 |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR（1本） |

書式（Issue の題、ブランチ、commit、PR の題）は、研究室のコーディングのガイドラインに合わせています。テンプレートの構成は、公開されている研究室のテンプレートを参考にし、文は書き直しました。

## PR の書き方

squash merge の commit の本文には PR の本文がそのまま入るので、テンプレートの注記は1行だけにし、書き方はここに置いています。

- 題：`<type>(<scope>): <要約>`（例：`impl(solver): 境界条件 B に対応する`）。type・scope は英語、要約は日本語。
- 変更と意図：何を、なぜ変えたか。読む人に見てほしい点があれば書く。
- 確かめ方と結果：実行したコマンドと結果（試験の数、出力の要点、図へのリンクなど）。例：
  - C++：`cmake --build build && ctest --test-dir build`
  - Python：`python -m pytest`
  - Rust：`cargo test`
- 実験の PR：実験ページへのリンクと、記録から結果を確かめたことを1行で。
- 関連 Issue：`Fixes #<番号>`。
- 認証情報・個人情報は貼らない。使わない欄は消してよい。

## エージェントが gh で作るとき

`gh issue create`・`gh pr create` を対話なしで使うと、テンプレートは使われません（`--body` が必須）。テンプレートの欄の見出し（Issue は `### <欄の名前>`、PR は `## <欄の名前>`）に沿って本文を書き、Issue には `--label type:<種類>` を付けます。テンプレートは次で読めます。

```sh
gh api repos/knnskit/.github/contents/.github/PULL_REQUEST_TEMPLATE.md --jq .content | base64 -d
gh api repos/knnskit/.github/contents/.github/ISSUE_TEMPLATE/10-impl.yml --jq .content | base64 -d
```

## 使うリポジトリで1回ずつ行うこと

フォームが付けるラベルは、使うリポジトリにも作っておく必要があります。

```sh
for l in type:impl type:exp type:spike type:bug type:docs; do gh label create "$l" -R <owner>/<repo>; done
```

squash merge の commit の本文に、PR の本文を含めます（題は PR の題）。

```sh
gh api -X PATCH repos/<owner>/<repo> -F allow_squash_merge=true -F allow_merge_commit=false -F allow_rebase_merge=false \
  -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY -F delete_branch_on_merge=true
```
