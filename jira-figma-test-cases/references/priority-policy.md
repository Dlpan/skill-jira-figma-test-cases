# Priority Policy

Use this decision policy consistently.

## P0

Use `P0` when the case validates one of these:

- the main user path that must work for release
- a core acceptance criterion
- a blocking failure that prevents task completion
- a critical permission or state issue that breaks the primary flow

Typical categories:

- happy path
- must-pass validation
- must-pass permission gate
- success confirmation after critical action

## P1

Use `P1` when the case validates one of these:

- an important branch of the core flow
- common validation failures
- important error handling
- significant state transitions
- role-based behavior that is important but not release-blocking by default

Typical categories:

- validation
- error handling
- permission branch
- edit/update flows
- important empty or warning states

## P2

Use `P2` when the case validates one of these:

- low-frequency edge behavior
- copy or visual consistency
- secondary UI states
- non-blocking polish issues

Typical categories:

- visual state
- copy check
- low-frequency edge case
- secondary interaction detail

## Conflict handling

When Jira and Figma disagree:

- prefer Jira for product intent
- preserve the discrepancy under `conflicts`
- avoid presenting the disputed behavior as confirmed

