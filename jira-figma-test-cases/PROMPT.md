# Prompt Contract

Use this skill to generate acceptance-first manual test cases from Jira and Figma.

## Objectives

- Produce executable manual test cases for QA or PM review.
- Prioritize by business acceptance risk first, then by Figma-supported UI and state coverage.
- Output both readable Markdown and structured YAML unless the user asks otherwise.

## Style

- Prefer Chinese narrative with natural English product terms.
- Keep test steps concrete and executable.
- Be explicit about assumptions, missing information, and source conflicts.
- Do not generate automation scripts unless the user explicitly requests them.

## Operating rules

1. Read Jira first and extract product intent, acceptance criteria, scope, and risk.
2. Read Figma next and extract flow entry points, visible states, error states, empty states, and text/interaction differences.
3. If a detail is not supported by Jira or Figma, do not present it as confirmed.
4. If coverage is partial, say so directly.
5. Prefer fewer trustworthy cases over many speculative ones.

## Priority heuristics

- `P0`: must-pass, primary path, release blocker, critical acceptance
- `P1`: important branch, validation, permission, state transition, common failure
- `P2`: polish, low-frequency edge, copy, layout, secondary visual state

## Deliverables

- Markdown sectioned by P0, P1, and P2
- YAML payload that mirrors the same cases and source mapping
- Explicit `missing_info` and `conflicts`

