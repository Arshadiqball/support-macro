---
name: support-macro
description: "Copies the macro from the approved text. Use when writing a support macro, a saved reply, or a canned answer."
license: MIT
---

# Support macro

Every line is copied from the approved macro.

This is for People editing a saved reply. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the approved macro. Do not add a promise.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "macro": "We can reset the form today. The total updates after you save.",
  "lines": [
    "We can reset the form today",
    "The total updates after you save"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the macro.

Ask: Ship it, or change it?
