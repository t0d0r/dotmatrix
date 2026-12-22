---
name: save-spec
description: Save a compressed specification of the current conversation (decisions, requirements, approach, open items, next steps) to a Markdown file. Use when the user wants to document, hand off or later resume the current work.
argument-hint: "[filename]"
---

# save-spec

Write the spec yourself, in this session. Do not hand it to a subagent: a new
subagent cannot see the conversation.

1. Choose the output path. Use the path given in the arguments: $ARGUMENTS
   If none is given, use `spec_<topic-slug>_<YYYYMMDD>.md` in the current directory,
   with a lowercase, hyphenated slug, for example `spec_nginx-log-parsing_20260205.md`.
2. If the file already exists, ask before overwriting it.
3. Write the spec with the template below. Leave out sections that have no content.
   Keep technical details exact, state each fact once, and redact secrets.
   List anything not explicitly agreed under Open Items.
4. Tell the user where the file is.

## Template

```
# SPEC: [Concise Title]

## Context
[1-2 sentences describing what this conversation was about]

## Decisions
- [Decision 1]: [Rationale if discussed]
- [Decision 2]: [Rationale if discussed]

## Requirements
- [REQ-1] [Requirement description]
- [REQ-2] [Requirement description]

## Technical Approach
[Bullet points of agreed technical direction]

## Constraints
- [Any limitations, boundaries, or non-negotiables]

## Open Items
- [ ] [Unresolved question or decision]
- [ ] [Item needing further discussion]

## Next Steps
1. [Immediate action item]
2. [Follow-up action]

## Key Code/Config (if applicable)
[Any specific code snippets, commands, or configurations that were finalized]
```
