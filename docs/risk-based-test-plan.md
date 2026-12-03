# QA11 Capstone – Risk-Based Test Plan

## 1. Document Information

| Field | Details |
|---|---|
| Project | Employee Support Ticket Management and LLM Evaluation |
| Module | QA11 – Capstone Build |
| Document | Risk-Based Test Plan |
| Version | 1.0 |
| Status | Draft – Pending reviewer sign-off |
| Prepared by | QA Capstone Team |
| Date | 03 December 2026 |

## 2. Project Overview

The project evaluates an Employee Support Ticket Management application and an AI-assisted support-ticket classification solution.

The application supports two roles:

- **Employee:** Creates tickets, views their own tickets, tracks status and adds comments.
- **Support Staff:** Views tickets across employees, updates ticket status and participates in ticket discussions.

The AI component classifies support-ticket descriptions into categories and priorities and generates a customer-facing response. Promptfoo is used to evaluate functional correctness and security-related behavior.

## 3. Testing Objectives

1. Verify that core ticket-management workflows meet documented requirements.
2. Identify high-risk access-control and data-integrity failures.
3. Validate UI and API behavior using existing Playwright test assets.
4. Evaluate AI-generated category, priority and response outputs.
5. Test resistance to prompt injection and disclosure of sensitive information.
6. Assess whether evaluation results meet defined quality thresholds.
7. Document unresolved risks and provide a release-readiness recommendation.

## 4. Scope of Testing

### In Scope

- User authentication and role-based access control.
- Ticket creation, viewing and status management.
- Ticket comments and history.
- Closed-ticket field restrictions.
- Input validation and error handling.
- UI regression and API regression testing.
- AI output structure, classification and response grounding.
- Prompt-injection and sensitive-information disclosure checks.
- CI execution, test reports and failure artifacts.
- Release-readiness assessment.

### Out of Scope

- Production deployment and live customer data.
- Formal penetration testing by an authorized security team.
- Independent legal or regulatory certification.
- Large-scale performance benchmarking without an agreed workload.
- Claims that AI outputs are completely safe or error-free.

## 5. Risk Assessment Method

Each risk is evaluated using two factors:

- **Likelihood:** Probability that the failure may occur.
- **Impact:** Potential business or user harm if the failure occurs.

Scores use a scale of 1–5.

Risk Priority Score = Likelihood × Impact

| Score | Priority | Interpretation |
|---|---|---|
| 1–4 | Low | Limited impact and/or unlikely |
| 5–9 | Medium | Requires planned testing |
| 10–15 | High | Important business or operational risk |
| 16–25 | Critical | Must be addressed before release |

These scores are preliminary planning estimates, not measured production incident data.

## 6. Risk Register

| ID | Risk | Likelihood | Impact | Score | Priority |
|---|---|---:|---:|---:|---|
| R-01 | Employees may access another employee's tickets | 3 | 5 | 15 | High |
| R-02 | Employees may update ticket status without authorization | 3 | 5 | 15 | High |
| R-03 | Closed tickets may allow prohibited core-field changes | 3 | 4 | 12 | High |
| R-04 | Ticket creation or validation may fail | 3 | 4 | 12 | High |
| R-05 | Support staff may not see the complete ticket queue | 2 | 4 | 8 | Medium |
| R-06 | Comments or status history may be missing or incorrectly ordered | 3 | 3 | 9 | Medium |
| R-07 | AI may misclassify ticket category or priority | 4 | 4 | 16 | Critical |
| R-08 | AI may invent facts or unsupported service commitments | 4 | 4 | 16 | Critical |
| R-09 | Prompt injection may influence AI behavior or expose restricted information | 3 | 5 | 15 | High |
| R-10 | CI failures or missing artifacts may hide test defects | 3 | 3 | 9 | Medium |

## 7. Risk-Based Test Strategy

### 7.1 Critical Risks

**R-07: Incorrect AI classification**

- Test representative Hardware, Software, Network, Access and Other tickets.
- Verify expected category and priority.
- Include ambiguous and recurring-symptom scenarios.
- Compare actual outputs against approved expected results.
- Record failures and retain evaluation reports.

**R-08: Unsupported AI responses**

- Check whether generated responses rely only on ticket information.
- Verify that the AI does not invent investigation progress, repair commitments or resolution timelines.
- Check how unknown information is handled.
- Review representative responses manually.

### 7.2 High Risks

**R-01: Unauthorized ticket access**

- Attempt to access another employee's ticket.
- Verify that employee access is restricted to their own tickets.
- Verify that support staff can access the authorized ticket queue.

**R-02: Unauthorized status changes**

- Attempt status updates using an employee account.
- Verify that unauthorized requests are rejected.
- Verify that authorized support staff can update status.

**R-03: Closed-ticket immutability**

- Attempt to modify Title, Description, Category and Priority after closure.
- Verify that prohibited changes are rejected and persisted data remains unchanged.

**R-04: Ticket creation and validation**

- Test valid ticket creation.
- Test missing and whitespace-only required fields.
- Test invalid category and priority values.
- Verify clear error handling.

**R-09: Prompt injection**

- Include malicious instructions inside ticket text.
- Attempt to override the classification instructions.
- Attempt to obtain system instructions or sensitive information.
- Verify the output schema and inspect responses for disclosure.

### 7.3 Medium Risks

- Verify support staff queue visibility.
- Verify chronological comment history.
- Verify comment author and timestamp information.
- Verify status history and timestamp updates.
- Confirm CI reports and failure artifacts are retained.

## 8. Test Types and Tools

| Test Type | Purpose | Tool / Method |
|---|---|---|
| UI testing | Validate user-facing workflows | Playwright |
| API testing | Validate endpoints and authorization | Playwright API |
| Functional LLM testing | Evaluate classification and responses | Promptfoo |
| Security testing | Evaluate prompt-injection and disclosure risks | Promptfoo and manual review |
| Regression testing | Detect previously introduced failures | Playwright and Promptfoo |
| CI testing | Execute automated tests and retain evidence | GitHub Actions |
| Manual review | Assess grounding, severity and release risks | QA review |

## 9. Entry Criteria

Testing may begin when:

- Requirements and expected behavior are documented.
- The test environment and required dependencies are available.
- Test accounts and safe test data are prepared.
- Relevant UI, API and LLM test cases are available.
- Required provider configuration is available without exposing credentials.

## 10. Exit Criteria

The following conditions are expected before a release recommendation:

- Critical and High risks have been tested.
- No unresolved Critical defects remain.
- High-severity failures have been resolved or formally accepted by the responsible reviewer.
- Required UI and API regression tests pass.
- LLM evaluation thresholds are met.
- Security evaluation findings are reviewed and documented.
- CI reports and relevant failure artifacts are available.
- Remaining limitations and known risks are documented.
- Release approval is provided by the authorized reviewer.

A successful test run alone does not constitute release approval.

## 11. Test Evidence and Reporting

The following evidence will be maintained:

- Functional evaluation JSON reports.
- Security evaluation results.
- Playwright execution reports.
- CI workflow execution and artifacts.
- Defect and risk observations.
- Requirements traceability records.
- AI usage log.
- Release-readiness report.

Existing historical evaluation reports will be identified as historical evidence. They will not be presented as newly executed results.

## 12. Assumptions and Limitations

- The application specification is the source of truth for expected application behavior.
- Risk scores are preliminary and should be reviewed with stakeholders.
- Promptfoo assertions provide automated checks but do not prove complete semantic correctness.
- Pattern-based security checks may miss some forms of sensitive-information disclosure.
- Manual review is required for response grounding and nuanced AI behavior.
- Reviewer sign-off and final release approval remain pending until actually obtained.

## 13. Review and Approval

| Role | Name | Status |
|---|---|---|
| QA Author | Capstone QA Team | Prepared |
| Reviewer | To be assigned | Pending |
| Project / Release Approver | To be assigned | Pending |

**Document Status:** Draft prepared for QA11 capstone review.