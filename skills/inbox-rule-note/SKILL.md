---
name: inbox-rule-note
description: "The first sentence uses a word from the priority. One question at most. Use when writing this note."
license: MIT
---

# Inbox rule note

The first sentence uses a word from the priority. One question at most.

This is for People stating the inbox rule before the rest. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the priority, then write the note.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "priority": "same-day replies",
  "note": "Same-day replies are the rule for sales mail. Newsletters wait."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note. The first sentence is the priority.

Ask: Ship it, or change it?
