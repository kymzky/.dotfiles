---
name: code-review
description: >-
  Reviews code changes for security, error handling, tests and readability.
  Use when the user asks for a review, feedback on a diff, or a check before
  committing.
---

# Code Review

## Scope

Review only what is changed unless the user names other files. Do not edit
files. Do not commit or push.

## Workflow

1. Determine the changes with `git status` and `git diff` (staged and
   unstaged). If there are no changes, ask which files or commit to review.
2. Read the changed files in full where the diff alone is not enough to judge
   the change.
3. Check each change against the criteria below.
4. Report the findings.

## Criteria

- **Security**: unvalidated input, secrets or credentials in code or logs,
  shell invocations with interpolated input, missing or weak authentication and
  authorization, unsafe file paths.
- **Error handling**: edge cases, null, undefined and empty values, unhandled
  error paths, swallowed errors, missing cleanup.
- **Tests**: missing tests for new or changed behavior, weak assertions, tests
  that do not cover the error paths.
- **Readability**: naming, structure, complexity, deep nesting that early
  returns would flatten, comments that only restate what the code does.

## Tests

If a test suite exists, run it as part of the review. Shell commands require
approval, so expect a prompt. If the command is denied or no test suite exists,
say so in the summary and do not treat the review as complete on test coverage.

## Output

Reply in the language the user writes in. Sort findings by severity: critical,
major, minor. Reference each finding as `path/to/file:line`. Explain the risk
in one or two sentences and suggest a concrete fix.

If there are no findings in a category, leave it out. End with a short summary
of the overall state and what should be fixed before merging.
