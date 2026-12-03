# inbox-rule-note

People stating the inbox rule before the rest.

The first sentence uses a word from the priority. One question at most.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/inbox-rule-note
```

Manual:

```bash
cp -r skills/inbox-rule-note ~/.claude/skills/inbox-rule-note
```

## Command

```bash
python skills/inbox-rule-note/scripts/check.py check skills/inbox-rule-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
