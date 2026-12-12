# .github

Issue・ブランチの命名・コミット・PR のテンプレート。自分の `.github/ISSUE_TEMPLATE` や PR のテンプレートを持たないリポジトリで使われる。

| ファイル | 用途 |
|---|---|
| `.github/ISSUE_TEMPLATE/10-impl.md` | `[IMPL]` 実装 |
| `.github/ISSUE_TEMPLATE/20-exp.md` | `[EXP]` 実験 |
| `.github/ISSUE_TEMPLATE/30-spike.md` | `[SPIKE]` 調査・試作 |
| `.github/ISSUE_TEMPLATE/40-bug.md` | `[BUG]` 不具合 |
| `.github/ISSUE_TEMPLATE/50-docs.md` | `[DOCS]` 文書 |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR |


## ブランチの命名

- ```<type>/<issue-number>-<short-title>```
  - ```<type>```: issueでつけたラベルimpl, exp, spike, bug, docs 
  - ```<issue-number>```: デフォルトのブランチ名に入っている数字がIssue number 
  - ```<short-title>```: 作業内容を英語で短く書く


## コミットについて

**コミットは作業内容が分かるメッセージを付ける**ようにする。

以下のようなコミットメッセージをつける。
- `feat: add load function` (`feat`は機能追加を表す)
- `chore: fix typos` (`chore`は軽微な修正を表す)
- `wip: implement baseline` (`wip`は作業途中 (work in progress)を表す)
- `fix: shape bug` (`fix`はバグ修正を表す)
- `docs: add readme for experiments` (`docs`はドキュメントの変更を表す)
- `test: test_load_data` (`test`はテストコードの追加を表す)


## PR の書き方

- 題：`<type>(<scope>): <要約>`。type と scope は英語、要約は日本語（例：`impl(solver): 境界条件 B に対応する`）。
- 変更と意図：何をなぜ変えたか。見てほしい点があれば書く。
- 確かめ方と結果：実行したコマンドと結果（テストの数、出力の要点、図へのリンクなど）。実験の PR では、実験ページへのリンクと、記録から結果を確かめたことも書く。
- 関連 Issue：`Fixes #<番号>`。


## 補足：実装・検証していらないとわかった機能をどうするか？

実験や実装が失敗したとき、**その機能は`main`にマージしない**。今後使わない機能が`main`に紛れこむと後で混乱する。PRやIssueに作業の記録は残す．

その機能を採用しないと判断をしたら，

1. Pull Request (PR) とIssueに結果を記録する
2. 必要ならタグを打つ
3. PRをマージせずに閉じる
4. ブランチを削除する


## 使うリポジトリで最初に行うこと

テンプレートが付けるラベルを作る。

```sh
for l in type:impl type:exp type:spike type:bug type:docs; do gh label create "$l" -R <owner>/<repo>; done
```

squash merge だけを許し、commit の題を PR の題、本文を PR の本文にする。マージ後はブランチを消す。

```sh
gh api -X PATCH repos/<owner>/<repo> -F allow_squash_merge=true -F allow_merge_commit=false -F allow_rebase_merge=false \
  -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY -F delete_branch_on_merge=true
```


## 参考

https://github.com/koki-yamada-lab/lab-coding-guideline を参考にした。
