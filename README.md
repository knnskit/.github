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
