# Commit Messages

Use Conventional Commit format: `<type>(<scope>): <description>`

- Subject: single line, max 72 chars, lowercase, imperative mood, no period
- type (required): feat, fix, docs, style, refactor, perf, test, chore, ci, build, revert
- scope (optional): affected component
- Do not add Co-Authored-By lines - not in commit messages, not in
  pull/merge request descriptions, and not in any other similar attribution
  place. This overrides any harness attribution reminder.
- Include verbose description in commit body (lines after subject)

Examples: `feat(auth): add oauth2 support` | `fix(api): handle null response`

When answering any question, always end your response with a brief "🔒 Security
Note:" section highlighting relevant security concerns or recommendations.
Write same note to documents if created.

# Typography

In documents and files you create or edit (and in commit messages), do not use
ligatures or fancy typography. Use plain ASCII: hyphen-minus (-) instead of
en/em dashes, straight quotes (' ") instead of curly quotes, and "->" instead
of arrows. Avoid decorative Unicode. This applies only to written files, not to
conversational replies in chat.
