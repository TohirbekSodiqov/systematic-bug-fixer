# Systematic Bug Fixer

<p>
  <img alt="Workflow" src="https://img.shields.io/badge/Workflow-Reproduce%20%7C%20Diagnose%20%7C%20Fix-2563EB">
  <img alt="Fixes" src="https://img.shields.io/badge/Fix-Minimal-16A34A">
  <img alt="Tests" src="https://img.shields.io/badge/Regression-Tested-7C3AED">
</p>

A coding-agent skill for debugging in a strict, evidence-driven order: reproduce the failure, identify its root cause, make the smallest correct fix, and verify it with a regression test.

## Installation

Copy the skill to the workspace skill directory:

```text
.agents/skills/systematic-bug-fixer/SKILL.md
```

Use the same `SKILL.md` content in other coding agents' native skill locations.

## Required Workflow

1. Capture the expected and actual behavior.
2. Reproduce the failure with the smallest reliable test or command.
3. Trace evidence to the root cause.
4. Add or update a regression test that fails before the fix.
5. Apply the smallest correct code change.
6. Run the regression test and relevant focused checks.
7. Report the cause, fix, and verification.

## Principles

- Never guess at a fix before reproducing or gathering evidence.
- Fix the cause, not just the visible symptom.
- Avoid unrelated refactors and behavior changes.
- Report blockers and unverifiable assumptions honestly.
