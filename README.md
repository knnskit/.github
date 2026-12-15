# GitHub 運用ガイドライン

研究・開発における Issue、ブランチ、コミット、PR の
運用方法と共通テンプレートを管理する。

作業の目的、実装上の判断、検証結果を記録し、
後から変更の経緯を追跡できる状態を維持することを目的とする。

このリポジトリのテンプレートは、独自のテンプレートを持たない
各リポジトリで使用する。

## 基本方針

- 1 Issue = 1 Branch を原則とする。
- 作業範囲は Issue に記載した内容に限定する。
- Issue は原則として1週間以内に完了できる規模に分割する。
- 同じ情報の重複記載を避け、詳細は参照先へのリンクで示す。
- 実験や実装を採用しなかった場合も、得られた知見を記録する。
- 認証情報、個人情報、機密データは記載しない。

## 開発の流れ

1. Issue を作成し、目的・制約・完了条件を定義する。
2. Issue に対応するブランチを作成する。
3. 必要な調査を行い、作業計画を立てる。
4. 実装・実験・検証を行う。
5. PR を作成し、方針と理由・変更・証跡・未確認事項を記録する。
6. レビューを行い、採否を判断する。
7. 採用する変更を squash merge し、作業ブランチを削除する。

軽微な修正については、各リポジトリの運用に応じて
Issue・ブランチ・PR の作成を省略する。

## 記録の役割

| 記録先 | 記載する内容 |
|---|---|
| Issue | 作業の目的、制約、完了条件 |
| Issue のコメント | 必要に応じて作業計画、議論、方針の変更 |
| ブランチ | Issue に対応する作業 |
| コミット | 個々の変更内容 |
| PR | 採用した方針と理由、変更内容、検証結果、未確認事項 |
| 実験ページ | 実験条件、再現手順、データ、結果、解釈 |

## Issue

作業の種類に応じてテンプレートを選択する。

| 種類 | 用途 | テンプレート |
|---|---|---|
| [IMPL] | 機能の追加・変更・リファクタリング | 実装 |
| [EXP] | 仮説検証・性能評価・比較・分析・可視化 | 実験 |
| [SPIKE] | 調査・試作・技術選定 | 調査・試作 |
| [BUG] | 不具合の修正 | 不具合 |
| [DOCS] | 文書・手順書・説明の追加や修正 | 文書 |

### タイトル

[TYPE] <作業内容>

例：

- [IMPL] 境界条件 B に対応する
- [EXP] 時間刻み幅が数値誤差に与える影響を調べる
- [SPIKE] GPU による並列計算の適用可能性を調べる
- [BUG] 初期条件が出力結果に反映されない
- [DOCS] 実験の再現手順を整理する

### 本文

すべての Issue に以下の3項目を記載する。

| 項目 | 内容 |
|---|---|
| 概要（目的） | なぜ取り組むのか、何を実現・解明したいのか |
| 制約 | 守るべき条件、変更対象外の範囲、比較の前提 |
| 完了条件 | 作業が完了したことを客観的に判断できる条件 |

完了条件はチェックリスト形式で記載する。

実験では、仮説が支持されなかった場合も、
必要な検証を行い、その結果と判断根拠を記録できれば完了とする。

### EXP と SPIKE の使い分け

- EXP は、仮説や評価基準に基づいて検証を行う場合に使用する。
- SPIKE は、不確実な点を調べ、次の方針を判断する場合に使用する。

## ブランチ

### 命名規則

<type>/<issue-number>-<short-title>

| 要素 | 内容 |
|---|---|
| type | Issue の種類に対応する英小文字 |
| issue-number | 対応する Issue の番号 |
| short-title | 作業内容を表す短い英語。単語はハイフンでつなぐ |

例：

- impl/12-add-boundary-condition
- exp/23-evaluate-time-step
- spike/34-investigate-gpu
- bug/45-fix-initial-condition
- docs/56-update-reproduction-guide

作業中に対象範囲外の課題を発見した場合は、
必要に応じて別の Issue を作成する。

## コミット

変更の目的や内容を追跡できる単位でコミットする。

### メッセージ

<type>(<scope>): <summary>

scope は必要に応じて省略する。

| type | 用途 | 例 |
|---|---|---|
| feat | 機能追加 | feat(solver): add periodic boundary conditions |
| fix | 不具合修正 | fix(io): correct array dimensions |
| docs | 文書の変更 | docs: update experiment guide |
| test | テストの追加・修正 | test(solver): verify convergence |
| chore | 設定・保守・その他の変更 | chore: update dependencies |
| refactor | 振る舞いを維持した構造改善 | refactor(solver): extract integration logic |
| perf | 処理速度・メモリ使用量の改善 | perf(matrix): reduce allocations |

作業ブランチでの一時保存に限り、`wip` を使用する。
`wip` は squash merge 後の統合先の履歴には残さない。

## Pull Request

PR テンプレート を使用する。

### タイトル

<type>(<scope>): <要約>

type は対応する Issue の種類を使用する。
scope は変更対象を表す短い単語とする。

例：

- impl(solver): 周期境界条件に対応する
- exp(solver): 時間刻み幅と数値誤差の関係を評価する
- spike(gpu): 並列計算の適用可能性を調査する
- bug(io): 初期条件が反映されない不具合を修正する
- docs(experiment): 実験の再現手順を整理する

### 本文

冒頭に対応する Issue への参照を記載する。

- Fixes #12：マージ時に Issue を閉じる。
- Relates to #12：Issue を閉じずに関連付ける。

| 項目 | 内容 |
|---|---|
| 方針と理由 | 採用した方法と判断理由。必要に応じて代替案や計画との差異 |
| 変更 | 主な変更内容と影響範囲 |
| 証跡 | Issue の完了条件を満たす根拠 |
| 未確認 | 未検証の項目、残る制約、既知の問題 |

目的は対応する Issue を参照し、レビューに必要な場合のみ補足する。

証跡には、判断に必要な結果の要点を記載する。
詳細なログ、実験条件、図表などは参照先へのリンクを示す。

### レビューとマージ

- Issue の完了条件と制約を満たしていることを確認する。
- 必要なレビューと承認を経て squash merge する。
- squash commit のタイトルと本文には PR のタイトルと本文を使用する。
- マージ後は不要になった作業ブランチを削除する。

## 採用しなかった実装・実験の扱い

検証の結果、採用しないと判断した変更は main にマージしない。

同じ試行の繰り返しを防ぎ、将来の研究や開発に活用できるように、
判断の根拠と得られた知見を残す。

1. PR に試した方法、検証結果、採用しない理由を記録する。
2. Issue に結論と関連する PR・実験ページへのリンクを残す。
3. 再利用や比較のために必要な場合はタグを作成する。
4. PR をマージせずに閉じる。
5. 必要な記録が残っていることを確認し、作業ブランチを削除する。

## リポジトリの初期設定


### ラベル

テンプレートで使用するラベルを対象リポジトリに作成する。

```
repo="<owner>/<repo>"

for label in type:impl type:exp type:spike type:bug type:docs; do
  gh label create "$label" --repo "$repo"
done
```

### マージ設定

以下の設定を適用する。

- squash merge のみ許可する。
- squash commit のタイトルと本文に PR のタイトルと本文を使用する。
- マージ後に作業ブランチを自動削除する。

```
repo="<owner>/<repo>"

gh api -X PATCH "repos/$repo" \
  -F allow_squash_merge=true \
  -F allow_merge_commit=false \
  -F allow_rebase_merge=false \
  -f squash_merge_commit_title=PR_TITLE \
  -f squash_merge_commit_message=PR_BODY \
  -F delete_branch_on_merge=true
```

## 参考

本ガイドラインは、以下の資料を参考に作成した。

- [koki-yamada-lab / lab-coding-guideline](https://github.com/koki-yamada-lab/lab-coding-guideline/tree/main)
