# YouTube Subscription Feature: Test Plan

Test plan and test cases for the YouTube channel **Subscribe** feature
(free channel subscriptions, not paid memberships).

## Contents

| File | Description |
|---|---|
| [`docs/YouTube_Subscription_Test_Plan.xlsx`](docs/YouTube_Subscription_Test_Plan.xlsx) | Test plan, test cases and summary |

## Workbook Sheets

| Sheet | Contents |
|---|---|
| Test Plan | Scope, tools, environment, test data, entry/exit criteria, risks |
| Test Cases | 26 test cases (SUB-001 to SUB-026) |
| Summary | Counts by priority and automation type |

## Scope
- **In scope:** Subscribe, Unsubscribe, notification bell settings, Subscriptions feed,
  signed-out flow
- **Out of scope:** Paid memberships, YouTube Premium, video playback

## Coverage

| Area | Test cases |
|---|---|
| Subscribe | SUB-001 to SUB-007 |
| Unsubscribe | SUB-008 to SUB-011 |
| Notifications (bell) | SUB-012 to SUB-015 |
| Signed-out behaviour | SUB-016, SUB-017 |
| Subscriptions feed | SUB-018, SUB-019 |
| UI | SUB-020, SUB-021 |
| Negative | SUB-022 to SUB-024 |
| Compatibility | SUB-025 |
| Cleanup | SUB-026 |

## Test Case Columns
`ID` · `Module` · `Scenario` · `Preconditions` · `Test Steps` · `Expected Result` · `Priority` · `Automation`

- **Priority:** High / Medium / Low
- **Automation:** Yes / Partial / Manual

## Planned Approach
- Automation with Selenium WebDriver (Java)
- Reuse a pre-authenticated Chrome profile to avoid Google's sign-in block on automated browsers
- Use a dedicated test account, never a personal one

## Status
- [x] Test plan and test cases

## Contributing
1. Create a branch from `main`
2. Update the spreadsheet and keep test case IDs unique and sequential
3. Open a pull request
