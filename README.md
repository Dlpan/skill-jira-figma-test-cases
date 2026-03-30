# Jira + Figma Test Cases Skill

This project contains a cross-tool skill that turns a Jira ticket and one or more Figma links into prioritized manual test cases.

The skill is optimized for:

- acceptance-first coverage
- P0 / P1 / P2 prioritization
- dual output: human-readable Markdown plus structured YAML
- explicit assumptions, missing information, and Jira/Figma conflicts

Primary package entry:

- `jira-figma-test-cases/SKILL.md`

Concrete examples:

- `examples/sample-requests.md`
- `examples/sample-output.md`

This repository is intentionally tool-neutral at the project level so it can be adapted for Codex, Cursor, Claude Code, or other agent runtimes.
