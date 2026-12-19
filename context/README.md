# context/

Raw context, one unit per file. This is the material content is drawn from.

## Frontmatter

```
---
date: YYYY-MM-DD
kind: build-log
subject: What this entry is about
sources:
  - <the repo, PR, log, or host that backs this>
---
```

## Kind

- `build-log`: what was built, the commands run, the results.
- `incident`: what broke, the cause, the fix, the receipt.
- `decision`: what was decided, why, and the alternative considered.
- `measurement`: what was measured, the numbers, how it was measured.
- `observation`: what was noticed, and why it matters.

## Rules

- Raw means real. Capture it as it happened, with receipts.
- Never write up a measurement you did not take.
- No invented names, no placeholder that ships.
- No publication status. This is the input; publishing happens downstream.