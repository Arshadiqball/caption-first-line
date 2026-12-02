# caption-first-line

People writing a caption that hides the point under the fold.

The keyword is in the first 125 characters. At most five hashtags, all from the allow list. The caption is within 2200 characters.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/caption-first-line
```

Manual:

```bash
cp -r skills/caption-first-line ~/.claude/skills/caption-first-line
```

## Command

```bash
python skills/caption-first-line/scripts/check.py check skills/caption-first-line/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
