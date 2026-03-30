---
name: jira-figma-test-cases
description: Generate P0, P1, and P2 manual test cases from a Jira ticket plus one or more Figma links. Use when the user wants executable test cases, regression coverage, acceptance checklists, or QA-ready validation output grounded in Jira acceptance criteria first and supplemented by Figma flows, states, and UI details.
---

# Jira + Figma Test Cases

This file is one adapter entry for this skill. The tool-agnostic definition lives in `skill.yaml`, and the reusable output guidance lives in `PROMPT.md` plus `references/`.

Use this skill when the user provides a Jira ticket and at least one Figma link and wants prioritized manual test cases or an acceptance/regression checklist.

Default posture:

- Treat Jira as the source of product intent.
- Treat Figma as a supplement for flows, states, copy, and UI details.
- Produce manual test cases, not automation scripts.
- Prefer Chinese narrative with useful English product terms preserved.
- Return both Markdown and YAML unless the user explicitly asks for a single format.

## Normalize the input

Accept these inputs:

- Jira key or Jira URL
- One or more Figma page, flow, frame, or prototype links
- Optional scope override such as `full ticket`, `specific flow`, or `specific frame`
- Optional platform such as `web`, `desktop`, or `mobile`
- Optional depth such as `lean`, `standard`, or `deep`
- Optional output mode such as `markdown`, `yaml`, or `both`
- Optional supporting context such as PR links, requirement docs, or existing test cases

If the user does not specify optional fields, use these defaults:

- `scope`: full ticket
- `platform`: infer from Jira/Figma wording; otherwise `web`
- `test_depth`: standard
- `language`: Chinese with useful English product terms preserved
- `output_mode`: both
- `priority_policy`: acceptance-first

## Build context in this order

Use sources in this priority order:

1. Jira for summary, user story, acceptance criteria, scope, constraints, and release risk.
2. Figma for page states, interaction paths, copy, empty states, validation states, and visible branches.
3. Optional supporting inputs for implementation clues or already-known regression areas.

If Jira is missing acceptance criteria:

- continue from summary and description
- mark those inferred areas under `assumptions` and `missing_info`

If Figma only shows overview-level design:

- generate flow-level coverage only
- do not invent detailed UI states that are not visible

If Jira and Figma disagree:

- keep Jira as the primary source of intent
- record the mismatch in `conflicts`
- avoid silently resolving the discrepancy unless the user explicitly tells you which source wins

## Prioritization policy

Always apply these rules:

- `P0`: main business path, core acceptance criteria, release-blocking failures, must-pass launch validation
- `P1`: important branches, common error handling, validation rules, permissions, state transitions, high-value regressions
- `P2`: low-frequency paths, visual consistency, copy, polish, secondary UI states, non-blocking edge interactions

Priority source order:

1. Jira user story, acceptance criteria, and release/business risk
2. Figma-supported user-visible states and transitions
3. Down-rank Figma-only details by one level unless they clearly block the main path

Never promote a purely visual tweak to `P0` unless it clearly blocks task completion or violates a core requirement.

## Required Markdown output

Follow the structure in `references/markdown-template.md`.

Always include:

- Feature summary
- Source summary
- Scope and excluded scope
- P0 test cases
- P1 test cases
- P2 test cases
- Risks and clarification questions

For each test case, include at minimum:

- `id`
- `priority`
- `title`
- `objective`
- `preconditions`
- `steps`
- `expected_results`
- `source_mapping`
- `reason_for_priority`
- `automation_candidate`
- `notes_or_gaps`

## Required YAML output

Follow the structure in `references/yaml-schema-example.yaml`.

Always include:

- `feature_summary`
- `assumptions`
- `coverage`
- `test_cases`
- `missing_info`
- `conflicts`

Every `test_cases[]` item must include:

- `id`
- `priority`
- `category`
- `title`
- `objective`
- `preconditions`
- `steps`
- `expected`
- `source_refs`
- `reason_for_priority`
- `automation_candidate`
- `risk_tags`
- `notes_or_gaps`

## Coverage rules

Make sure the final set covers:

- main happy path from entry to success state
- required acceptance criteria
- visible branch flows in Figma
- validation and error states that are explicit in Jira or visible in Figma
- permissions or role-driven differences when they are part of the requirement
- empty, loading, and failed states if they are explicitly shown or implied by acceptance criteria

Do not pad the output with generic cases that are not supported by the provided sources.

## Final response behavior

Keep the final user-facing response short. Mention:

- what scope you covered
- whether output includes both Markdown and YAML
- any important assumptions or missing information
- any Jira/Figma conflicts that require follow-up

## Examples

These requests should trigger the skill:

- `Use $jira-figma-test-cases for GRM-1234 and this Figma flow to generate P0/P1/P2 test cases.`
- `基于这个 Jira 和 Figma 帮我出一版 QA 可执行测试用例。`
- `把这个需求整理成回归清单，输出 markdown 和 yaml。`
- `给我一个 acceptance-first 的测试 case 草案，不要自动化脚本。`
