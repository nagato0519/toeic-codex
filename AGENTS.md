# Repository Guidelines

## Default Startup Behavior
When a new chat starts in this workspace, first consult this `AGENTS.md` before handling the request.

- Default behavior: inspect `AGENTS.md` and then check any relevant local files, references, or skills before producing content or making edits
- Do not treat a request as a standalone ChatGPT-style generation task by default when it is given inside this workspace
- If the user wants a lightweight one-off response without local repository inspection, they will say so explicitly, for example by mentioning `ChatGPT` in the instruction
- If such an explicit `ChatGPT`-style instruction is present, it is acceptable to answer directly without the usual local-file-first workflow unless the user also asks to use repository context

## Project Structure & Module Organization
This repository is a content-first TOEIC Part 5 / Part 6 prompt-spec set, not an application package.

- `TOEIC Part5/`: Part 5 の spec / prompt / review 資産
- `TOEIC Part5/Questions/`: Part 5 の学習者向け問題ファイル
- `TOEIC Part6/`: Part 6 の spec / prompt / review 資産とサンプル問題
- `skills/toeic-part5-question-generator/`: Part 5 用のローカル skill
- `skills/toeic-part6-question-generator/`: Part 6 用のローカル skill

Keep new Part 5 prompt, spec, and review files in `TOEIC Part5/`, student-facing Part 5 question files in `TOEIC Part5/Questions/`, and Part 6 assets in `TOEIC Part6/`. Use descriptive lowercase names with underscores.

## Local Skill Trigger
Always consult the relevant local skill when the request involves TOEIC Part 5 or TOEIC Part 6 content generation, refinement, or formatting.

### TOEIC Part 5

Always consult the local skill at `skills/toeic-part5-question-generator/SKILL.md` when the request involves TOEIC Part 5 content generation, refinement, formatting, or review-wrapper creation.

Trigger this skill when the user mentions any of the following or close variants:

- `TOEIC Part 5`
- `TOEICパート5`
- `Part5`
- `パート5`
- `sentence completion`
- `短文穴埋め`
- `テスト問題`
- `テストクエスチョン`
- `test question`
- `test_question`
- `問題作成`
- `問題生成`
- `解答解説`
- `review wrapper`
- `Markdown`
- `MD`
- `本番寄り`
- `実戦寄り`
- creating files such as `test_question_01.md` in `TOEIC Part5/Questions`

When this skill is triggered, also use these bundled references as needed:

- `skills/toeic-part5-question-generator/references/spec.md`
- `skills/toeic-part5-question-generator/references/output_format.md`
- `skills/toeic-part5-question-generator/references/improvement_notes.md`

Generated output files must follow these rules:

- save student-facing question files under `TOEIC Part5/Questions/`
- save ChatGPT review wrapper files under `TOEIC Part5/`
- use Japanese headings in learner-facing files
- number questions from `1`
- display blanks as underscore lines such as `______`
- do not display internal labels or category names
- use `正解` and `解説` only; combine grammatical cue, correct-answer reasoning, and distractor elimination in one `解説` paragraph per item (do not use a separate `根拠` label)
- keep the file ready to share directly with learners

### TOEIC Part 6

Always consult the local skill at `skills/toeic-part6-question-generator/SKILL.md` when the request involves TOEIC Part 6 content generation, refinement, or formatting.

Trigger this skill when the user mentions any of the following or close variants:

- `TOEIC Part 6`
- `TOEICパート6`
- `Part6`
- `パート6`
- `text completion`
- `テスト問題`
- `テストクエスチョン`
- `test question`
- `test_question`
- `問題作成`
- `問題生成`
- `解答解説`
- `Markdown`
- `MD`
- `本番寄り`
- `実戦寄り`
- creating files such as `test_question_01.md`

When this skill is triggered, also use these bundled references as needed:

- `skills/toeic-part6-question-generator/references/spec.md`
- `skills/toeic-part6-question-generator/references/output_format.md`
- `skills/toeic-part6-question-generator/references/improvement_notes.md`

Generated output files must follow these rules:

- save student-facing question files under `TOEIC Part6/`
- use Japanese headings
- number questions and blanks from `1`
- do not display internal labels like `Context`, `Grammar`, or `Text Insertion`
- use `正解` and `解説` only; combine passage-based cues, correct-answer reasoning, and distractor elimination in one `解説` paragraph per item (do not use a separate `根拠` label)
- keep the file ready to share directly with learners

## Build, Test, and Development Commands
There is no package manifest or automated build in this repository. Work is done by editing Markdown and validating content manually.

- `rg --files`: list repository files quickly
- `sed -n '1,160p' 'TOEIC Part5/part5_spec.md'`: inspect a Part 5 spec file without opening an editor
- `sed -n '1,160p' 'TOEIC Part6/part6_spec.md'`: inspect a Part 6 spec file without opening an editor
- `markdownlint AGENTS.md 'TOEIC Part5/*.md' 'TOEIC Part5/Questions/*.md' 'TOEIC Part6/*.md'`: optional Markdown lint if `markdownlint` is installed locally

## Coding Style & Naming Conventions
Write in Markdown with short sections, explicit headings, and compact bullet lists. Prefer clear instructional Japanese or English, depending on the file’s current language. Use fenced code blocks for prompts and JSON-like output examples. Name new example files with patterns such as `test_question_03.md` or `review_notes.md`.

## Testing Guidelines
Testing is editorial rather than executable. Before submitting changes, verify that:

- generation rules still require the correct item count for the target part and 1 unique answer per item
- Part 5 question sets still require exactly 30 questions with 4 choices each, with `正解` and a single combined `解説` paragraph per item (no separate `根拠` label)
- Part 6 question sets still require exactly 4 questions with 1 unique answer per item, with `正解` and a single combined `解説` paragraph per item (no separate `根拠` label)
- review criteria still reject ambiguity, external-knowledge dependence, and unnatural English
- any new sample question follows the established `## 本文`, `## 問題`, `## 解答・解説` structure

When adding examples, cross-check them against `review_checklist.md` and `bad_examples.md`.

## Commit & Pull Request Guidelines
Git history is not available in this workspace, so no repository-specific commit convention can be inferred. Use short imperative commit messages, for example: `Add stricter distractor rules to review checklist`.

Pull requests should summarize the changed document, explain why the update was needed, and include before/after snippets when prompt behavior or evaluation criteria changed.
