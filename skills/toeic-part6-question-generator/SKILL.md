---
name: toeic-part6-question-generator
description: Generate high-quality TOEIC Part 6 questions for Japanese learners when the task mentions TOEIC Part 6, TOEICパート6, Part6, パート6, text completion, テスト問題, test question, test_question, テストクエスチョン, 問題作成, 問題生成, 解答解説, Markdown, MD, 本番寄り, 実戦寄り, or creating files such as test_question_01.md in the TOEIC Part6 directory. Use this skill to write student-ready Markdown question files with Japanese headings, numbering that starts at 1, strong distractors, one text insertion question, and answer/explanation sections labeled 正解 and 解説 only (single combined explanation per item; no separate 根拠 label).
---

# TOEIC Part 6 Question Generator

このスキルは、`TOEIC Part6` 用の問題を「そのまま生徒に共有できるMarkdownファイル」として作るときに使う。

## 使う場面

- TOEIC Part 6 の問題を新規作成するとき
- 既存の Part 6 問題を本番寄りに改善するとき
- `test_question_01.md` のようなファイルを `TOEIC Part6` ディレクトリに保存するとき
- 問題文、選択肢、解答・解説まで含めた配布用ファイルを作るとき

## 必須ルール

- 出力先は、ユーザーが指定した `TOEIC Part6` 配下とする
- 1ファイルにつき本文1つ、設問4問
- 本文タイプは、E-mail / Information / Memo / Notice / Announcement / Article / Advertisement / Letter から自然なものを選ぶ
- 設問番号と本文中の空所番号は `1` から始める
- 見出しは日本語にする
- 問題タイプ名は表示しない
- `Answer` や `Evidence` は使わず、解答・解説は `正解` と `解説` のみとし、`解説` に本文中の手がかり・正答理由・誤答排除を1本の本文でまとめる（`根拠` ラベルは使わない）
- 選択肢 `A.` `B.` `C.` `D.` はそれぞれ独立した行に置き、選択肢どうしの間に空行を入れる
- 余計なメモ、難易度注記、内部向けラベルは入れない
- そのまま問題集として配布できる体裁にする

## 品質基準

- 目標難易度は公式TOEIC Part 6にできる限り近づける
- 難単語ではなく、自然なビジネス文書、文脈判断、もっともらしい誤答で本番らしさを作る
- 正答は必ず1つだけ
- 外部知識ではなく本文内の根拠だけで解けるようにする
- 文法・語彙問題、文脈問題、文挿入問題のバランスを取る
- 文挿入問題の誤答は「完全に無関係」ではなく、「一見入りそうだが前後の論理に合わない」ものにする
- 接続表現や語形問題の誤答は弱すぎないようにする
- 文書タイプの表示と本文の見た目を一致させる
- 文挿入問題は、挿入文が直前文と直後文の両方に論理的に接続することを確認する
- 誤答はトピック内にとどめつつ、接続関係、指示語、因果、運用ルールのどれかで明確に排除できるようにする

## 改善方針

- 接続問題では、明らかに外れる選択肢を避ける
- 接続問題では、正答以外も同じ文書トーンに合う語を優先し、「例示だけ極端に不自然」のような即消去型を減らす
- 語形問題では、露骨な `all + 複数名詞` の即答型を避け、文構造を軽く見る必要がある設計を優先する
- 文挿入問題では、正答以外も本文にありそうな文に寄せる
- 文挿入問題では、誤答も直前文または直後文のどちらか一方には合いそうに見える文にし、両方にはつながらないようにする
- 文体は、TOEICらしい事務文書寄りの自然な英語にする

## レビュー時の重点確認

- 表示上の文書タイプと本文の形式が一致しているか
- 接続問題で、誤答が話題外すぎて瞬時に消えないか
- 文挿入問題で、正答だけが前後2文の橋渡しをしているか
- 文挿入の誤答が、単に別話題なのではなく「話題は近いが位置が合わない」ものになっているか
- 解説で「なぜ他がダメか」を接続、指示語、因果、運用ルールの観点から説明できるか

## 標準フォーマット

```markdown
# TOEIC Part 6 テスト問題 XX

## 本文

次の[文書タイプ]を読み、空所に入る最も適切なものをそれぞれ4つの選択肢から1つ選びなさい。

[本文。空所は (1) 〜 (4)]

## 問題

### 1.
A. ...

B. ...

C. ...

D. ...

### 2.
...

## 解答・解説

### 1.
**正解:** A
**解説:** 本文中の決定打、正答理由、他選択肢が不適切な理由を1本の段落にまとめる。
```

## 作業手順

1. 既存の `test_question_XX.md` を確認し、次の番号を決める
2. 本文タイプと場面を決める
3. 本文を80〜130語程度で作る
4. 4つの空所を設計する
5. 誤答をすべて再点検し、弱すぎるものを避ける
6. 文挿入問題は、各選択肢を入れたときに直前文と直後文の両方を読み比べる
7. 文書タイプ表示、選択肢の改行、解説ラベルを確認して配布用Markdownとして整形する

## 参照ファイル

- 全体仕様は [references/spec.md](references/spec.md)
- 出力体裁は [references/output_format.md](references/output_format.md)
- 改善メモは [references/improvement_notes.md](references/improvement_notes.md)
