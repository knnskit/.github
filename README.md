# .github

knnskit のリポジトリで使う、既定の Issue と PR のテンプレートです。自分の `.github/ISSUE_TEMPLATE` や PR のテンプレートを持たないリポジトリで使われます。

| ファイル | 用途 |
|---|---|
| `.github/ISSUE_TEMPLATE/10-impl.md` | `[IMPL]` 実装 |
| `.github/ISSUE_TEMPLATE/20-exp.md` | `[EXP]` 実験 |
| `.github/ISSUE_TEMPLATE/30-spike.md` | `[SPIKE]` 調査・試作 |
| `.github/ISSUE_TEMPLATE/40-bug.md` | `[BUG]` 不具合 |
| `.github/ISSUE_TEMPLATE/50-docs.md` | `[DOCS]` 文書 |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR |

題（Issue・PR）、ブランチ、commit の書式は、研究室のコーディングのガイドラインに合わせています。テンプレートの構成は、公開されている研究室のテンプレートを参考にし、文は書き直しました。

## PR の書き方

squash merge では PR の本文が commit の本文になります。そのため、テンプレートには注記を1行だけ置き、書き方はここにまとめます。

- 題：`<type>(<scope>): <要約>`。type と scope は英語、要約は日本語（例：`impl(solver): 境界条件 B に対応する`）。
- 変更と意図：何をなぜ変えたか。見てほしい点があれば書く。
- 確かめ方と結果：実行したコマンドと結果（テストの数、出力の要点、図へのリンクなど）。実験の PR では、実験ページへのリンクと、記録から結果を確かめたことも書く。
- 関連 Issue：`Fixes #<番号>`。
- 使わない欄は消してよい。認証情報と個人情報は貼らない。

## gh で作るとき

対話で使えば、`gh issue create` ではテンプレートを選べ、`gh pr create` ではテンプレートが本文に入ります。対話なし（エージェントなど）では使われないので、テンプレートの見出し（Issue は `### <欄の名前>`、PR は `## <欄の名前>`）に沿って `--body` を書き、Issue には `--label type:<種類>` を付けます。テンプレートは次のコマンドで読めます。

```sh
gh api repos/knnskit/.github/contents/.github/PULL_REQUEST_TEMPLATE.md --jq .content | base64 -d
gh api repos/knnskit/.github/contents/.github/ISSUE_TEMPLATE/10-impl.md --jq .content | base64 -d
```

## 使うリポジトリで最初に行うこと

テンプレートが付けるラベルを作ります。

```sh
for l in type:impl type:exp type:spike type:bug type:docs; do gh label create "$l" -R <owner>/<repo>; done
```

squash merge だけを許し、commit の題を PR の題、本文を PR の本文にします。マージ後はブランチを消します。

```sh
gh api -X PATCH repos/<owner>/<repo> -F allow_squash_merge=true -F allow_merge_commit=false -F allow_rebase_merge=false \
  -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY -F delete_branch_on_merge=true
```
