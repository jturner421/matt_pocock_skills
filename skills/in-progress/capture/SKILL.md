---
name: capture
description: Capture one lesson from verified work in its cheapest durable form, a check, a coding standard, or a learning. Use when verified work proved a belief wrong, such as a diagnosed bug, a fixed review finding, or an approach that failed.
---

# Capture

Hold one **lesson** from verified work in the cheapest form that stops a repeat, where the next agent will read it. A lesson is a belief the work proved wrong, together with its correction.

One run holds one lesson. Product code stays as the work left it.

## 1. State the lesson

Write one sentence: what was believed, what is true, and the files it concerns. Take it from primary sources: the diff, the failing output, the review finding, the ticket.

When the work holds several candidates, take the one most likely to recur and carry the others to the report.

## 2. Bar

From the current tree, with no record of this lesson, would the next worker repeat the mistake or redo the investigation?

Search for what already carries the lesson: the code itself, a test, a lint or type rule, `CODING_STANDARDS.md`, `docs/learnings/`. When something carries it, the bar fails: write nothing and report the file that holds it. Effort spent and diff size say nothing about the bar.

## 3. Route to the owner

Some lessons belong to a record that already has an **owner**. Report those in a form the owner can use, and write nothing for them.

| The lesson is | Owner |
|---|---|
| A domain term or a business rule | The repo's glossary and rules, through the skill `docs/agents/domain.md` names for them |
| A consequential architecture choice | A decision record, which a person approves |
| Work left undone or a question for a person | The issue tracker, per `docs/agents/issue-tracker.md` |
| The agent's environment: navigation, tool cost, steering files | The `retro` skill, which the user runs |

## 4. Form

Read [FORM.md](./FORM.md), take the first form that holds, and write it.

## 5. Report

State the lesson, then each of these that applies:

- What was written, with its path, and the evidence that it holds.
- Why nothing was written, naming the file that already carries the lesson.
- Each routed lesson, with its owner and the text to hand over.
- The candidates left for another run.

Leave the commit to the caller.
