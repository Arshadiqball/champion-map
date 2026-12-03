# champion-map

People naming who will move a deal inside the buyer.

The step has an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/champion-map
```

Manual:

```bash
cp -r skills/champion-map ~/.claude/skills/champion-map
```

## Command

```bash
python skills/champion-map/scripts/check.py check skills/champion-map/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
