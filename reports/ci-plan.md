# CI Pipeline Plan

**Tool:** GitHub Actions, in the `playwright-ts-framework` repository

<div align="center">

| Trigger | Tests run | Browsers |
|:---:|:---:|:---:|
| Pull request | Smoke | Chromium |
| Push to main | Regression | Chromium |
| Manual or weekly | Regression | Chromium, Firefox, WebKit |

</div>

## Pipeline stages
1. Check out the code
2. Install Node.js and dependencies
3. Install browsers
4. Run tests
5. Upload the HTML report

## Rules
- Store test credentials in GitHub Secrets
- Keep failure screenshots and traces
- The pipeline fails if any test still fails after retries
- Tests that pass only on retry are marked flaky and investigated
