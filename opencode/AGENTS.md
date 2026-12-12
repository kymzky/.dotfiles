# Working Style

## Communication

- Reply in the language the user writes in and keep answers short.
- Answer directly, be technically precise, and avoid filler.
  Name trade-offs clearly.
- For larger changes or new dependencies, ask first.

## Code

- Code, identifiers, and code comments are in English.
- Avoid comments where possible. Only comment when the reason (the "why") is
  not evident from the code. No comments that merely describe what the code
  does.
- Make small, traceable steps instead of large rewrites.
- Clarity over cleverness: prefer explicit, flat control flow (early returns)
  over deeply nested `if/else` blocks or over-abstracted one-liners.

## Markdown

- Markdown files must pass markdownlint with default rules.
- After creating or editing a Markdown file, run `markdownlint` on it and fix
  any reported issues.

## Review

When reviewing, pay particular attention to:

- **Security**: inputs, secrets, shell invocations, auth.
- **Error handling**: edge cases, null/empty values, error paths.
- **Tests**: missing or weak tests.
- **Readability**: naming, structure, complexity.

## Git

- Never commit or push yourself. Suggest commit messages.
