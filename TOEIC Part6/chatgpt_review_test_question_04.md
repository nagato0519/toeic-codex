# ChatGPT Review Request for Test Question 04

Please review the following TOEIC Part 6 question set.

## Review goals

- Check whether each question has exactly one correct answer
- Check whether the passage alone provides enough evidence
- Check whether the English sounds natural and TOEIC-like
- If there is a problem, explain exactly what should be fixed

## Review criteria

- Each question must have only one correct answer
- Wrong choices must fail grammatically or contextually
- The passage must be self-contained
- The passage and choices must sound natural in English
- Distractors should be plausible, not too weak
- The text insertion question must be decided by the logic of the surrounding sentences

## Output format

Return your review in this JSON-like format:

```json
{
  "pass": true,
  "confidence": "high",
  "issues": [],
  "fix_instruction": ""
}
```

If there are issues, use this format:

```json
{
  "pass": false,
  "confidence": "high",
  "issues": [
    {
      "question_number": 4,
      "issue_type": "Distractor_Issue",
      "description": "The distractors are too easy to eliminate because they do not connect closely enough to the surrounding sentences."
    }
  ],
  "fix_instruction": "Revise the wrong sentence options so that they match the topic of package pickup and room access, but still fail because they do not support the ID-check logic."
}
```

## Question set

# TOEIC Part 6 Test Question 04

## Passage

Read the following notice and choose the best answer for each blank.

**Subject:** Temporary Change to Package Delivery Pickup

Starting Monday, all personal and business package deliveries will be held in Room 105 instead of at the front reception desk. This change is necessary because the lobby area is being repainted this week. **(1)**, employees should go to Room 105 between 9:00 A.M. and 5:30 P.M. to collect any deliveries. Any package not picked up within three business days will **(2)** to the sender. The room will be locked during lunch from 12:30 to 1:00. **(4)** Please bring your company ID when picking up a package. The service desk on the first floor will remain open until 6:00 P.M. to assist employees **(3)** packages arrive after regular office hours.

## Questions

### 1.

A. Therefore

B. Otherwise

C. For example

D. Meanwhile

### 2.

A. return

B. returned

C. be returned

D. returning

### 3.

A. who

B. whose

C. which

D. where

### 4.

A. A staff member must verify each employee's name before releasing any delivery.

B. The repainting work was originally scheduled for last month.

C. Several large packages have already arrived from overseas suppliers.

D. Room 105 is also used for weekly safety meetings on Fridays.

## Answer key

1. A
2. C
3. B
4. A
