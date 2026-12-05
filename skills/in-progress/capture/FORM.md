# Choosing the form

The bar has passed and no owner claims the lesson. Take the first form that holds. Before choosing, read the repo's lint, type and CI configuration and its `CODING_STANDARDS.md`, so the form lands in tooling the repo already runs.

## 1. A check

Holds when a test, a type, or a lint rule can detect the defect, it runs where the repo already runs its checks, and its failure tells the reader what to fix.

Write one of:

- A test that fails on the defect.
- A lint or policy rule, added or tightened in tooling the repo already runs. Tightening means enabling a rule, widening its scope, or raising its severity.

Write the failure message as a repair instruction: the next agent reads it at the moment of the mistake.

A check counts once it has gone red on the defect and green on the fix. Run it both ways and put both results in the report. A check that cannot be run both ways is reported as a proposal, and the lesson moves down to the next form.

## 2. A standard

Holds when an author must avoid the defect while writing, a reviewer can see it in a diff, and no check can detect it.

Add one condition to the existing `CODING_STANDARDS.md`, in that file's own style, stated so it stays true when names and numbers in the code change. A repo with no `CODING_STANDARDS.md` has chosen to have none: the lesson moves down to a learning.

## 3. A learning

Holds for reasoning that code, checks and the standards file cannot carry: a measured fact, an approach that was tried and rejected, a cause that took real investigation to find.

Write it per [LEARNING-FORMAT.md](./LEARNING-FORMAT.md).

## After a check or a standard

Apply the bar again to the updated tree. Write a learning only for what would still be lost, and have it name the check or standard it sits beside. A run writes at most one check or standard, and at most one learning.

## When the lesson has come back

A learning that already covers this lesson did not stop the repeat, so a note that has to be looked up is the form that failed. Try a check, then a standard. Once the stronger form holds, cut the learning down to what the stronger form cannot carry, or delete it.
