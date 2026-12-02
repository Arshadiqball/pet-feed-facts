# pet-feed-facts

Owners leaving feeding instructions a sitter cannot accidentally change.

The note names the food and contains no number. Leave the amount on the bag.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pet-feed-facts
```

Manual:

```bash
cp -r skills/pet-feed-facts ~/.claude/skills/pet-feed-facts
```

## Command

```bash
python skills/pet-feed-facts/scripts/check.py check skills/pet-feed-facts/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
