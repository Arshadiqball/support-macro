# support-macro

People editing a saved reply.

Every line is copied from the approved macro.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/support-macro
```

Manual:

```bash
cp -r skills/support-macro ~/.claude/skills/support-macro
```

## Command

```bash
python skills/support-macro/scripts/check.py check skills/support-macro/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
