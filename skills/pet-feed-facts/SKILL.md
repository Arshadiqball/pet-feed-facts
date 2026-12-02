---
name: pet-feed-facts
description: "Checks a pet feeding note so it names the food and cannot invent a dose or a count. Use when writing pet sitter instructions."
license: MIT
---

# Pet feeding note

The note names the food and contains no number. Leave the amount on the bag.

This is for Owners leaving feeding instructions a sitter cannot accidentally change. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the draft. Do not add a number, a dose, or a diagnosis.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "anchor": "blue bin",
  "fact": "for Nia",
  "draft": "Feed kibble from the blue bin for Nia the cat."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft. Add any real number yourself after the check, from the bottle, card, or form.

Ask: Ship it, or change it?
