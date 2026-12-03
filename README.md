# referrer-check

People setting a referrer policy the platform allows.

The policy is no-referrer or strict-origin-when-cross-origin.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/referrer-check
```

Manual:

```bash
cp -r skills/referrer-check ~/.claude/skills/referrer-check
```

## Command

```bash
python skills/referrer-check/scripts/check.py check skills/referrer-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
