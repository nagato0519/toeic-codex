# TOEIC Part 5 レビュープロンプト

以下の TOEIC Part 5 問題セットをレビューしてください。

## レビュー目的

- 各設問が一意に解けるか確認する
- 文の内部だけで解答根拠が取れるか確認する
- 英語が自然で、TOEIC Part 5 らしい品質・難易度になっているか確認する
- 問題が悪い場合は、再生成ではなく「どこをどう直すか」を具体的に返す

## 判定基準

- 各設問の正答は必ず 1 つだけ
- 誤答は文法的、語法的、意味的のいずれかで成立しない
- 外部知識に頼らず、文の内部の手がかりだけで解ける
- 正答を入れた英文と選択肢群が自然な英語になっている
- 誤答が弱すぎない
- 語彙問題では、自然な業務文脈とコロケーションが保たれている
- 接続問題では、前後の論理が 1 通りに定まる

## 必須レビュー観点

1. Uniqueness
   - 他の選択肢も成立しないか
   - 「より自然」レベルではなく、客観的に 1 つに絞れるか
2. Internal Evidence
   - 時制、数量、修飾関係、比較、先行詞、論理マーカーなどの決め手が文中にあるか
3. Language
   - 不自然な英語や不自然なコロケーションがないか
4. Distractor
   - 誤答が弱すぎないか
   - 語彙問題で同義語が並びすぎていないか
5. Explanation
   - 正答理由と誤答理由を論理的に説明できるか

## fail 条件

- 複数正答の可能性がある
- 文内に決め手が足りない
- 誤答が弱すぎる
- 英語やコロケーションが不自然
- 語彙問題で複数語が入り得る
- 接続問題で複数の論理関係が成立する

## 出力形式

以下の JSON 風フォーマットで返してください。

```json
{
  "pass": true,
  "confidence": "high",
  "issues": [],
  "fix_instruction": ""
}
```

問題がある場合は、`issues` に設問番号ごとの問題を入れ、`fix_instruction` で修正方法を具体的に書いてください。

```json
{
  "pass": false,
  "confidence": "high",
  "issues": [
    {
      "question_number": 12,
      "issue_type": "Uniqueness_Issue",
      "description": "Choice (A) and choice (C) can both complete the sentence naturally, so the answer is not uniquely determined."
    }
  ],
  "fix_instruction": "Add a decisive cue to the sentence, such as a comparison marker or a time expression, so that only one option remains grammatically and logically possible."
}
```
