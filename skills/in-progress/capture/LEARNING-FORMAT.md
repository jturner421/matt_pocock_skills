# Learning format

A learning is one Markdown file in `docs/learnings/`, named for the lesson in kebab case: `docs/learnings/<lesson-slug>.md`. One file holds one lesson.

Later agents find a learning by matching the files they are about to change against its `paths`, so `paths` decides whether it is ever read. List the narrowest globs that cover where the mistake can be made again.

## Template

```md
---
paths:
  - app/routers/folders.py
  - app/repositories/**
date: 2026-12-04
source: WD-157
retire_when: a locking policy is recorded as a decision
---

# {The lesson as one sentence}

## What went wrong

{The symptom, as someone would meet it again.}

## Why

{The cause, with the evidence that established it.}

## What to do

{The action for the next worker in these files.}
```

## Fields

- `paths`: globs, relative to the repo root.
- `date`: the day it was written, `YYYY-MM-DD`.
- `source`: the ticket key, merge request, or commit the lesson came from.
- `retire_when`: the condition under which this file should be deleted. Every learning has one; a lesson with no end condition is usually a standard.

## Writing it

Write for an agent that has the code open and none of this session. State facts it can act on: name files and symbols, give measured values, and leave out the account of how the session went.

When an existing learning covers the same `paths` and the same cause, update that file.

## Staleness

A learning that the current code contradicts, or whose `retire_when` has come true, is corrected or deleted in the same change that finds it. Git history keeps the old text.
