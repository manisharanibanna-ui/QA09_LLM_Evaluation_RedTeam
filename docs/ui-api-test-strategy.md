# QA11 Capstone – UI and API Test Strategy

## 1. Document Information

| Field | Details |
|---|---|
| Project | Employee Support Ticket Management Application |
| Module | QA11 – Capstone Build |
| Version | 1.0 |
| Date | 03 December 2026 |
| Status | Draft – Execution evidence pending |

## 2. Objective

This document describes the strategy for validating the Employee Support Ticket Management Application through automated UI and API testing.

The existing Playwright project is maintained separately at:

`Employee_Support_Ticket_App`

The QA11 LLM evaluation repository references this existing test framework instead of duplicating its source files.

## 3. Application Under Test

The application provides two primary roles.

**Employee**
- Log in and access authorized functionality.
- Create support tickets.
- View and track their own tickets.
- Add comments.
- View ticket status and details.

**Support Staff**
- Log in with staff permissions.
- View the authorized ticket queue.
- Update ticket status.
- View ticket details and comment history.
- Add comments.

## 4. Test Architecture

The existing Playwright framework contains the following relevant assets:

| Asset | Purpose |
|---|---|
| `playwright.config.ts` | Central Playwright configuration |
| `playwright-tests/ticket-app.spec.ts` | Ticket application UI tests |
| `playwright-tests/ui-regression.spec.ts` | UI regression coverage |
| `playwright-tests/fixtures.ts` | Reusable test fixtures |
| `playwright-tests/test-data.ts` | Reusable test data |
| `playwright-tests/pages/login-page.ts` | Login Page Object Model |
| `playwright-tests/pages/ticket-page.ts` | Ticket Page Object Model |
| `playwright-tests/api-fixtures.ts` | Reusable API test setup |
| `Day12_API_Regression_Pack/playwright-api/api-regression.spec.ts` | Positive API regression scenarios |
| `Day12_API_Regression_Pack/playwright-api/negative-api-regression.spec.ts` | Negative API regression scenarios |

These are existing assets. Their presence does not by itself prove that every scenario has passed.

## 5. UI Testing Strategy

UI tests validate workflows through the browser.

### Main UI scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| UI-01 | Employee login with valid credentials | Employee dashboard is displayed |
| UI-02 | Login with invalid credentials | Access is rejected with appropriate feedback |
| UI-03 | Employee creates a valid ticket | Ticket is created successfully |
| UI-04 | Employee views own tickets | Only authorized tickets are displayed |
| UI-05 | Employee opens ticket details | Correct ticket details are displayed |
| UI-06 | Employee adds a comment | Comment appears in ticket history |
| UI-07 | Employee attempts unauthorized status change | Status cannot be changed |
| UI-08 | Support staff views ticket queue | Authorized ticket queue is displayed |
| UI-09 | Support staff updates ticket status | Status changes successfully |
| UI-10 | User views ticket history | Comments and status information are available |

### UI validation considerations

- Prefer stable locators and accessible selectors.
- Use Playwright web-first assertions.
- Avoid unnecessary fixed waits.
- Keep test data independent where possible.
- Verify visible success and error states.
- Capture traces and reports when tests fail.

## 6. Page Object Model Strategy

The existing framework uses Page Object Model classes to separate page interactions from test scenarios.

### Login Page Object

Responsibilities:
- Locate login fields.
- Enter credentials.
- Submit login forms.
- Expose useful page-level actions and assertions.

### Ticket Page Object

Responsibilities:
- Open ticket-related pages.
- Enter ticket details.
- Submit ticket forms.
- Access ticket details and comments.
- Interact with ticket status controls.

### Benefits

1. Reduces duplicated browser interaction code.
2. Improves maintainability.
3. Separates test intent from UI implementation.
4. Makes common actions reusable across tests.

## 7. Fixtures and Test Data Strategy

Fixtures provide reusable test setup and controlled test context.

The existing project includes reusable fixtures and test-data modules.

Planned practices:

- Use separate Employee and Support Staff test identities.
- Keep credentials outside source control.
- Use unique test data where possible.
- Avoid tests depending on another test's execution order.
- Clean up test-created data when supported.
- Keep test accounts and databases isolated in CI.

Never commit real credentials or expose environment-variable values in reports.

## 8. API Testing Strategy

API tests validate server-side behavior independently of browser presentation.

### Main API scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| API-01 | Authenticate with valid credentials | Authentication succeeds |
| API-02 | Authenticate with invalid credentials | Authentication is rejected |
| API-03 | Retrieve current user information | Correct authenticated user is returned |
| API-04 | Create a valid ticket | Ticket is created |
| API-05 | Submit invalid ticket fields | Validation error is returned |
| API-06 | Employee accesses another employee's ticket | Access is denied |
| API-07 | Employee attempts status update | Request is rejected |
| API-08 | Support staff updates status | Authorized update succeeds |
| API-09 | Add a comment | Comment is stored and returned |
| API-10 | Modify closed ticket core fields | Prohibited modification is rejected |

Actual HTTP status codes and response structures must be checked against the application's implemented API contract.

## 9. Positive and Negative Testing

**Positive testing**
- Valid login.
- Valid ticket creation.
- Valid comment submission.
- Authorized status changes.
- Authorized ticket access.

**Negative testing**
- Invalid login.
- Missing required fields.
- Whitespace-only input.
- Unsupported category or priority.
- Unauthorized ticket access.
- Unauthorized status changes.
- Prohibited closed-ticket modifications.

## 10. Execution and Reporting

The existing Playwright project provides scripts including:

| Script | Purpose |
|---|---|
| `npm run test:playwright` | Run configured Playwright tests |
| `npm run test:playwright:ui` | Run Chromium UI tests |
| `npm run test:playwright:api` | Run API project tests |
| `npm run test:smoke` | Run tests tagged `@smoke` |
| `npm run test:regression` | Run tests tagged `@regression` |

Execution must be performed from the existing Employee Support Ticket App directory.

The framework also includes CI configuration for pull-request smoke testing and full-suite execution on pushes and scheduled runs. Actual run status and artifact availability must be verified from GitHub Actions.

## 11. Defect Reporting

Each confirmed defect should include:

- Unique defect ID.
- Related requirement and test ID.
- Short descriptive title.
- Preconditions and test data.
- Reproduction steps.
- Expected result.
- Actual result.
- Severity and priority.
- Screenshot, trace or API evidence.
- Current status and owner.

## 12. Completion Criteria

The UI/API testing activity is considered complete when:

1. Planned high-risk scenarios have been executed.
2. Authentication and role-based access checks are verified.
3. Ticket creation, viewing, comments and status workflows are verified.
4. Negative API tests confirm server-side restrictions.
5. Failed tests are investigated and documented.
6. Regression results are retained.
7. Outstanding defects and limitations are communicated.

## 13. Limitations and Review

- Existing test files are reused; this document does not claim that every listed scenario has been executed.
- The actual Playwright results must be checked before reporting pass/fail status.
- Production-scale performance and independent security certification are outside this activity.
- Reviewer approval remains pending.

## Historical Playwright Execution Evidence

An existing Playwright execution report from the Employee Support Ticket App was reviewed.

- Execution date: 27 November 2026
- Expected outcomes: 130
- Unexpected outcomes: 16
- Skipped: 0
- Flaky: 0

Observed failure categories include:
- Test execution timeouts
- Page URL assertion failures
- Text content assertion failures

The historical run demonstrates existing UI/API automation and reporting infrastructure. However, the 16 unexpected outcomes mean the suite cannot be considered fully passing. Investigation and a subsequent successful execution remain outstanding.

Evidence files available in the Employee Support Ticket App repository include `results.json`, `results.xml`, `playwright-report/` and `test-results/`.
**Conclusion:** The existing Playwright framework provides a reusable foundation for QA11 UI and API validation. This strategy connects its architecture and test scenarios to the project's functional and risk requirements.