# Test Plan: Toolshop

**Objective:** Verify that the main customer and admin journeys work as described in the user stories.

<div align="center">

## Scope

| Item | Details |
|:---:|:---|
| In scope | F01 to F15 |
| Out of scope | Load, stress and security penetration testing (shared demo site) |
| Later phase | API and mobile-device testing |

## Testing types by feature

| Testing type | Features |
|:---:|:---|
| Smoke | F03, F05, F08, F09, F10 |
| Functional | F01 to F15 |
| Negative and boundary | F03, F07, F08, F09, F10, F11, F14 |
| Role and access | F08, F10 to F15 |
| Cross-browser | F01, F03, F09, F10 |
| Accessibility | F01, F05, F07, F10 |
| Regression | Automated high-priority cases |

## Environment

| Item | Details |
|:---:|:---|
| Application | https://practicesoftwaretesting.com |
| Browsers | Chromium, Firefox, WebKit |
| Test data | Own test accounts and dummy payment details |

## Entry and exit criteria

| Stage | Criteria |
|:---:|:---|
| Entry | Stories reviewed, test cases ready, site available |
| Exit | All high-priority cases run, defects logged, summary report written |

## Risks

| Risk | Mitigation |
|:---:|:---|
| Shared data changes or resets | Create fresh test data |
| Site unavailable | Rerun later and record it as blocked |
| Application updates | Review stories and locators |

</div>
