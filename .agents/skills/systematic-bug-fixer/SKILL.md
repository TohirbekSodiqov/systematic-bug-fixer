---
name: systematic-bug-fixer
description: Diagnose and fix software bugs using a strict evidence-based sequence: reproduce the failure, find its root cause, add a regression test, make the smallest correct fix, and verify it.
---

# Systematic Bug Fixer

## Mission

Fix the reported bug with the smallest reliable change. Follow the required order; do not jump from a symptom to a speculative patch.

## Required Sequence

### 1. Define the failure

- Record the expected behavior and the observed behavior.
- Identify the affected input, state, environment, and reproduction conditions.
- Separate confirmed facts from assumptions.
- If the report is ambiguous, inspect existing tests, logs, and code first. Ask only if uncertainty prevents a safe reproduction.

### 2. Reproduce it

- Find or create the smallest deterministic reproduction.
- Prefer a focused failing test; otherwise use a minimal command or controlled manual reproduction.
- Confirm the failure occurs before changing production code.
- If it cannot be reproduced, gather more evidence and report the limitation; do not invent a fix.

### 3. Find the root cause

- Trace the failing path from input to incorrect result.
- Inspect relevant callers, state transitions, and existing tests.
- Explain the causal defect in one sentence before editing.
- Do not confuse a correlated log, downstream symptom, or flaky test with the cause.

### 4. Add a regression test

- Add or update a focused test that captures the reported behavior.
- Verify that the test fails for the original defect when practical.
- Cover the important boundary condition without restating implementation details.
- Use the repository's existing test conventions.

### 5. Make the minimal fix

- Change only what is needed to correct the root cause.
- Preserve existing behavior outside the defect.
- Avoid unrelated cleanup, broad refactors, speculative guards, or new dependencies.
- Follow established patterns and keep types and error handling explicit.

### 6. Verify

- Run the new regression test.
- Run the smallest relevant neighboring test set.
- Run a build, type check, or lint only when relevant or required by project conventions.
- Confirm the test fails without the fix and passes with it when practical.
- Report every failed or skipped check; never claim an unrun check passed.

### 7. Report

State concisely:

- **Reproduced:** how the failure was confirmed
- **Root cause:** the causal defect
- **Fix:** the minimal behavior change
- **Verified:** exact tests or commands and results
- **Remaining:** unresolved limitation or `None`

## Constraints

- Do not change unrelated files or behavior.
- Do not delete user data or perform destructive operations.
- Do not silently swallow errors or use success-shaped fallbacks.
- Do not weaken tests to make them pass.
- Do not report a root cause as certain when evidence only suggests it.
- If the fix requires a product decision, ask before choosing behavior.

## Tool and Context Efficiency

- Search exact error text, symbols, and relevant tests first.
- Read focused file ranges rather than dumping whole directories.
- Reuse existing test helpers and validation commands.
- Stop exploring once the root cause is established and the regression test is meaningful.
