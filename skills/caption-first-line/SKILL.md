---
name: caption-first-line
description: "The keyword appears in the first 125 characters, hashtags stay on the allow list, and there are at most five. Use when writing an Instagram or LinkedIn caption."
license: MIT
---

# Caption first line

The keyword is in the first 125 characters. At most five hashtags, all from the allow list. The caption is within 2200 characters.

This is for People writing a caption that hides the point under the fold. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the keyword and the hashtags you are willing to use.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "keyword": "invoice",
  "allowed_tags": [
    "books",
    "ops"
  ],
  "caption": "The invoice total has to match the lines. #books #ops"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the caption and mark the first 125 characters.

Ask: Ship it, or change it?
