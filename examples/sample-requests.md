# Sample Requests

- `Use $jira-figma-test-cases for GRM-1234 and https://figma.com/... to generate markdown and yaml test cases.`
- `基于这个 Jira 和 2 个 Figma frame，给我一版 acceptance-first 的 P0/P1/P2 测试用例。`
- `输出标准深度的回归清单，不要自动化脚本，只要手工 test cases。`

## Realistic Example Request

```text
Use $jira-figma-test-cases for GRM-2481 and these Figma links to generate acceptance-first P0, P1, and P2 manual test cases in both Markdown and YAML.

Jira:
- GRM-2481

Figma:
- https://www.figma.com/design/abc123/Booking-Flow?node-id=2101-44012
- https://www.figma.com/design/abc123/Booking-Flow?node-id=2101-44103
- https://www.figma.com/design/abc123/Booking-Flow?node-id=2101-44288

Context:
- Scope: specific flow
- Flow: Create booking from calendar side panel
- Platform: web
- Test depth: standard
- Output mode: both
- Priority policy: acceptance-first
```
