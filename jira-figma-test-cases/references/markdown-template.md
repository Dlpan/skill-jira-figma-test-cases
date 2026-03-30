# Markdown Template

Use this structure for the human-readable output.

```md
# <Feature or Ticket Title>

## 功能摘要

- Jira: <ticket summary and business intent>
- Figma: <what flow or frame set was reviewed>
- Platform: <web/desktop/mobile>
- Scope: <full ticket / specific flow / specific frame>
- Test depth: <lean/standard/deep>

## 来源摘要

### Jira

- User story: <summary>
- Acceptance criteria:
  - <ac 1>
  - <ac 2>
- Key risks:
  - <risk 1>

### Figma

- Covered flows:
  - <flow 1>
- Visible states:
  - <state 1>
- Not directly visible:
  - <missing ui state>

## 测试范围与不覆盖项

- In scope:
  - <scope item>
- Excluded:
  - <excluded item>

## P0 Test Cases

### <CASE_ID> - <Title>

- Priority: P0
- Objective: <objective>
- Preconditions:
  - <item>
- Steps:
  1. <step>
  2. <step>
- Expected results:
  - <expected>
- Source mapping:
  - Jira: <AC or description reference>
  - Figma: <frame or flow reference>
- Reason for priority: <why this is P0>
- Automation candidate: <yes/no/partial>
- Notes or gaps:
  - <note>

## P1 Test Cases

<repeat same structure>

## P2 Test Cases

<repeat same structure>

## 风险与澄清问题

- Assumptions:
  - <assumption>
- Missing info:
  - <missing info>
- Conflicts:
  - <conflict>
```

