---
name: toeic-part5-question-generator
description: Generate or refine TOEIC Part 5 question sets and related Markdown assets for Japanese learners when the task mentions TOEIC Part 5, TOEICパート5, Part5, パート5, sentence completion, 短文穴埋め, test question, test_question, 問題作成, 問題生成, 解答解説, review wrapper, Markdown, MD, 本番寄り, 実戦寄り, or creating files such as test_question_01.md in the TOEIC Part5/Questions directory. Use this skill to create student-ready files with Japanese headings, underscore blanks, numbering that starts at 1, a fixed 30-question mix, and answer/explanation labels 正解 and 解説 (single combined explanation paragraph per item, no separate 根拠 label).
---

# TOEIC Part 5 Question Generator

このスキルは、`TOEIC Part5` 用の問題と関連資産を、再利用しやすい手順で作るときに使う。

## 使う場面

- TOEIC Part 5 の問題セットを新規作成するとき
- 既存の Part 5 問題を本番寄りに改善するとき
- `TOEIC Part5/Questions/test_question_01.md` のような学習者向けファイルを作るとき
- `chatgpt_review_test_question_01.md` のような外部レビュー依頼ファイルを作るとき
- Part 5 の spec / prompt / review 資産を、作問フローに合わせて更新するとき

## 最初に見るファイル

- 全体条件は [references/spec.md](references/spec.md)
- 出力体裁は [references/output_format.md](references/output_format.md)
- 改善観点は [references/improvement_notes.md](references/improvement_notes.md)

タスクが仕様変更まで含む場合は、必要に応じて `TOEIC Part5/` 直下の `part5_spec.md`, `writing_rules.md`, `generator_prompt.md`, `review_prompt.md`, `review_checklist.md`, `bad_examples.md` も確認する。

## 必須ルール

- 学習者向け問題ファイルは `TOEIC Part5/Questions/` に保存する
- 外部レビュー用ラッパーは `TOEIC Part5/` 直下に保存する
- 1セットは 30 問、各設問は 1 文 1 空所、4 択
- 出題配分は `8 / 6 / 4 / 4 / 8` を守る
- 各文は原則 10〜24 語、1〜2節程度
- 空欄は `______` の underscore 表記にする
- 学習者向けファイルは日本語見出しにし、内部カテゴリ名は表示しない
- 解答・解説は `正解` と `解説` のみとし、`解説` には文中の決定打・正答理由・誤答排除を1本のテキストでまとめる（`根拠` ラベルは使わない）
- 正答は必ず 1 つだけにし、文の内部情報だけで解けるようにする
- 公式サンプルは形式確認のみに使い、文面は新規作成する

## 作業手順

1. 既存の `TOEIC Part5/Questions/test_question_*.md` を確認し、次の番号を決める
2. 今回の依頼が「問題生成」「既存問題の改善」「レビューラッパー作成」「仕様資産の更新」のどれかを切り分ける
3. 問題生成なら、固定配分に従って 30 問の設計表を先に決める
4. 各設問で、正答・誤答 3 つ・決め手・解説ポイントをセットで作る
5. 学習者向け Markdown に整形し、必要ならレビューラッパーに問題文と解答キーを転記する
6. 最後に、30 問そろっているか、番号が 1 始まりで一致しているか、blank が underscore になっているかを確認する

## レビュー時の重点確認

- 語彙問題で複数語が入り得ないか
- 接続問題で前後の論理が 1 通りに定まるか
- 品詞問題の誤答が弱すぎないか
- 不自然なコロケーションや機械翻訳調がないか
- 解説で他の選択肢を論理的に落とせるか

## 参照ファイル

- [references/spec.md](references/spec.md)
- [references/output_format.md](references/output_format.md)
- [references/improvement_notes.md](references/improvement_notes.md)
