# Realistic Sample Output

This example shows what a realistic skill response could look like for:

- Jira: `GRM-2481`
- Flow: `Create booking from calendar side panel`
- Platform: `web`
- Scope: `specific flow`
- Test depth: `standard`

## Example Markdown Output

```md
# GRM-2481 - Create Booking From Calendar Side Panel

## 功能摘要

- Jira: Groomers can create a booking from the calendar side panel without leaving the calendar page.
- Figma: Reviewed default form, validation state, and success state for the side-panel booking flow.
- Platform: web
- Scope: specific flow
- Test depth: standard

## 来源摘要

### Jira

- User story: As a front-desk user, I want to create a booking from the calendar side panel so I can schedule faster without context switching.
- Acceptance criteria:
  - AC1: User can create a booking from the calendar side panel with required fields only.
  - AC2: Required field validation appears inline before submission.
  - AC3: Successful save closes the panel and shows the new booking on the selected calendar slot.
- Key risks:
  - Calendar context may be lost after save.
  - Validation may be inconsistent between inline fields and summary banner.

### Figma

- Covered flows:
  - Side panel default state
  - Required field validation state
  - Successful save state
- Visible states:
  - Empty customer selector
  - Service selector with selected item
  - Disabled save button before minimum required fields are complete
  - Inline validation under required inputs
- Not directly visible:
  - API failure state
  - Permission-restricted behavior

## 测试范围与不覆盖项

- In scope:
  - Create booking using required fields only
  - Validate inline required-field behavior
  - Confirm booking appears in the intended calendar slot after save
- Excluded:
  - Editing an existing booking
  - Multi-service package behavior not shown in the provided flow
  - Backend permission matrix not present in Jira or Figma

## P0 Test Cases

### P0-001 - Create booking successfully with minimum required fields

- Priority: P0
- Objective: Validate the primary booking creation path succeeds from the calendar side panel.
- Preconditions:
  - User has access to create bookings.
  - Calendar page is loaded with an available slot.
- Steps:
  1. Open the side panel from an empty calendar slot.
  2. Select a customer.
  3. Select one required service.
  4. Keep other optional fields unchanged.
  5. Click Save.
- Expected results:
  - Save succeeds without page navigation.
  - Side panel closes after success.
  - New booking appears in the originally selected calendar slot.
  - Booking card shows the selected customer and service.
- Source mapping:
  - Jira: AC1, AC3
  - Figma: Default form, success state
- Reason for priority: This is the must-pass launch path and directly maps to the core acceptance criteria.
- Automation candidate: yes
- Notes or gaps:
  - Success toast content is not confirmed because it is not visible in the provided Figma frames.

### P0-002 - Preserve selected calendar context after successful save

- Priority: P0
- Objective: Confirm the booking is created in the intended date/time slot instead of a default or stale slot.
- Preconditions:
  - User has access to create bookings.
  - Calendar slot is selected from the target groomer column and time row.
- Steps:
  1. Open the create-booking side panel from a specific empty slot.
  2. Fill required fields with valid data.
  3. Click Save.
- Expected results:
  - The created booking appears under the same groomer column and selected time.
  - No booking is created in a different slot.
- Source mapping:
  - Jira: AC3
  - Figma: Success state placement reference
- Reason for priority: Wrong slot placement would break the core business outcome even if save technically succeeds.
- Automation candidate: yes
- Notes or gaps:
  - Cross-timezone handling is not covered because timezone behavior is not described in Jira or Figma.

## P1 Test Cases

### P1-001 - Required field validation blocks submission

- Priority: P1
- Objective: Verify the form prevents save when required inputs are missing.
- Preconditions:
  - User can open the create-booking side panel.
- Steps:
  1. Open the side panel from an empty slot.
  2. Leave customer empty.
  3. Select no service.
  4. Click Save.
- Expected results:
  - Submission does not complete.
  - Inline validation appears for each missing required field.
  - User remains in the side panel with entered values preserved.
- Source mapping:
  - Jira: AC2
  - Figma: Validation state
- Reason for priority: Validation is a key acceptance branch but is secondary to the success path.
- Automation candidate: yes
- Notes or gaps:
  - The exact wording of the validation copy should only be asserted if it is visible in Figma or Jira.

### P1-002 - Save button state updates after required fields become valid

- Priority: P1
- Objective: Verify the CTA state reflects form validity during the create flow.
- Preconditions:
  - User can access the create-booking side panel.
- Steps:
  1. Open the side panel with all fields empty.
  2. Observe the Save button state.
  3. Fill the required customer and service fields.
  4. Re-check the Save button state.
- Expected results:
  - Save is disabled or non-actionable before required fields are complete.
  - Save becomes actionable after required fields are valid.
- Source mapping:
  - Jira: AC1, AC2
  - Figma: Default form, validation state
- Reason for priority: This supports a major validation branch and reduces accidental invalid submissions.
- Automation candidate: yes
- Notes or gaps:
  - Button disabled styling can be visually checked, but exact token values are out of scope for this test.

### P1-003 - Draft input is preserved after inline validation appears

- Priority: P1
- Objective: Confirm users do not lose already-entered data when validation triggers.
- Preconditions:
  - User can access the create-booking panel.
- Steps:
  1. Open the side panel.
  2. Select a customer.
  3. Leave service empty.
  4. Click Save.
- Expected results:
  - Validation appears for the missing service field.
  - The selected customer remains populated.
  - The side panel stays open.
- Source mapping:
  - Jira: AC2
  - Figma: Validation state
- Reason for priority: This is a common recovery path that materially affects form usability.
- Automation candidate: partial
- Notes or gaps:
  - Customer search result persistence is not visible in the provided design.

## P2 Test Cases

### P2-001 - Inline validation copy and spacing match the provided design

- Priority: P2
- Objective: Check that visible validation presentation is consistent with the reviewed Figma state.
- Preconditions:
  - Validation has been triggered for at least one required field.
- Steps:
  1. Trigger inline validation in the side panel.
  2. Compare the rendered error presentation with the Figma validation frame.
- Expected results:
  - Validation appears under the intended field.
  - Error copy, spacing, and emphasis generally match the design.
- Source mapping:
  - Jira: AC2
  - Figma: Validation state
- Reason for priority: This is user-visible quality polish but should not block release if the functional behavior is correct.
- Automation candidate: partial
- Notes or gaps:
  - Pixel-perfect visual review is better handled by manual QA or screenshot comparison tooling.

### P2-002 - Side panel closes with no stale draft state after successful save

- Priority: P2
- Objective: Verify the panel UI resets cleanly after success.
- Preconditions:
  - A booking has been created successfully once in the same session.
- Steps:
  1. Complete a successful booking creation.
  2. Reopen the create-booking side panel from another empty slot.
- Expected results:
  - The panel opens in a fresh create state.
  - No stale customer or service data is carried over from the previous booking.
- Source mapping:
  - Jira: inferred from create-flow completion
  - Figma: Success state followed by default state
- Reason for priority: This is a low-frequency follow-up state that affects polish and repeat usability.
- Automation candidate: partial
- Notes or gaps:
  - This behavior is inferred because Jira does not explicitly describe post-success reset rules.

## 风险与澄清问题

- Assumptions:
  - The user has permission to create bookings.
  - Booking creation is intended to stay within the calendar page without full-page navigation.
- Missing info:
  - API failure behavior is not shown.
  - Permission-denied behavior is not described.
  - Unsaved-change close behavior is not described.
- Conflicts:
  - Jira requires inline validation, while the design may also imply a top-level summary pattern; the source of truth for mixed validation presentation should be confirmed.
```

## Example YAML Output

```yaml
feature_summary:
  ticket: "GRM-2481"
  title: "Create booking from calendar side panel"
  platform: "web"
  scope: "specific flow"
  test_depth: "standard"
  output_mode: "both"
assumptions:
  - "User has permission to create bookings."
  - "Booking creation stays in the calendar context without full-page navigation."
coverage:
  jira_acceptance_criteria:
    - id: "AC1"
      text: "User can create a booking from the side panel with required fields only."
    - id: "AC2"
      text: "Required field validation appears inline before submission."
    - id: "AC3"
      text: "Successful save closes the panel and shows the booking on the selected slot."
  figma_frames:
    - name: "Side panel default state"
      ref: "node-id=2101:44012"
    - name: "Validation state"
      ref: "node-id=2101:44103"
    - name: "Success state"
      ref: "node-id=2101:44288"
  excluded_scope:
    - "Edit booking flow"
    - "Permission matrix behavior"
test_cases:
  - id: "P0-001"
    priority: "P0"
    category: "happy path"
    title: "Create booking successfully with minimum required fields"
    objective: "Validate the primary booking creation path succeeds from the calendar side panel."
    preconditions:
      - "User has access to create bookings."
      - "Calendar page is loaded with an available slot."
    steps:
      - "Open the side panel from an empty calendar slot."
      - "Select a customer."
      - "Select one required service."
      - "Click Save."
    expected:
      - "Save succeeds without page navigation."
      - "Side panel closes after success."
      - "New booking appears in the originally selected calendar slot."
    source_refs:
      jira:
        - "AC1"
        - "AC3"
      figma:
        - "Side panel default state"
        - "Success state"
    reason_for_priority: "This is the must-pass launch path."
    automation_candidate: "yes"
    risk_tags:
      - "core-flow"
      - "release-blocker"
    notes_or_gaps:
      - "Success toast copy is not confirmed."
  - id: "P1-001"
    priority: "P1"
    category: "validation"
    title: "Required field validation blocks submission"
    objective: "Verify the form prevents save when required inputs are missing."
    preconditions:
      - "User can open the create-booking side panel."
    steps:
      - "Open the side panel."
      - "Leave required fields empty."
      - "Click Save."
    expected:
      - "Submission does not complete."
      - "Inline validation appears for each missing required field."
    source_refs:
      jira:
        - "AC2"
      figma:
        - "Validation state"
    reason_for_priority: "Important validation branch."
    automation_candidate: "yes"
    risk_tags:
      - "validation"
    notes_or_gaps:
      - "Exact validation copy should only be asserted when confirmed."
missing_info:
  - "API failure state is not shown."
  - "Permission-denied behavior is not described."
conflicts:
  - jira_ref: "AC2"
    figma_ref: "Validation state"
    summary: "Mixed inline and summary validation presentation should be confirmed."
```

## Why This Example Is Useful

- It shows a concrete prompt instead of a placeholder request.
- It demonstrates how P0, P1, and P2 are split by business criticality, not by random completeness.
- It shows how the skill should handle inferred behavior, missing information, and source conflicts.
