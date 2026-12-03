# QA11 Capstone – Requirements Traceability Matrix

## 1. Document Information

| Field | Details |
|---|---|
| Project | Employee Support Ticket Management and LLM Evaluation |
| Module | QA11 – Capstone Build |
| Version | 1.0 |
| Date | 03 December 2026 |
| Status | Draft – Pending reviewer sign-off |

## 2. Purpose

This matrix connects project requirements to identified risks, planned test scenarios, test methods and available evidence. It helps confirm that important requirements have corresponding tests and that test results can be traced back to project expectations.

## 3. Application Requirements Traceability

| Requirement ID | Requirement | Risk ID | Test Scenario | Test Method | Evidence / Status |
|---|---|---|---|---|---|
| REQ-01 | Users must authenticate before accessing protected functionality. | R-01, R-02 | Verify login behavior and protected routes. | UI + API | Existing Playwright authentication tests; execution status to verify |
| REQ-02 | Employees can create support tickets with required fields. | R-04 | Submit valid ticket details and verify ticket creation. | UI + API | Existing ticket creation tests; execution status to verify |
| REQ-03 | Ticket title must contain 1–200 characters and cannot be blank. | R-04 | Test empty, whitespace-only, valid and over-limit titles. | UI + API | Validation scenarios; execution status to verify |
| REQ-04 | Ticket category must be a supported category. | R-04 | Test Hardware, Software, Network, Access, Other and invalid values. | API + UI | Validation scenarios; execution status to verify |
| REQ-05 | Ticket priority must be Low, Medium or High. | R-04 | Test valid and invalid priority values. | API + UI | Validation scenarios; execution status to verify |
| REQ-06 | New tickets must have Open status by default. | R-04 | Create a ticket and verify its initial status. | UI + API | Planned verification |
| REQ-07 | Employees may view only their own tickets. | R-01 | Attempt to access another employee's ticket. | API + UI | Existing access-control tests; execution status to verify |
| REQ-08 | Support staff may view all authorized tickets. | R-05 | Verify support staff queue visibility. | UI + API | Existing support dashboard tests; execution status to verify |
| REQ-09 | Only support staff may update ticket status. | R-02 | Attempt status update as Employee and Support Staff. | API + UI | Existing role and status tests; execution status to verify |
| REQ-10 | Supported statuses are Open, In Progress, Resolved and Closed. | R-02 | Verify valid status transitions and reject invalid values. | API + UI | Planned verification |
| REQ-11 | Ticket comments must record author and time in chronological order. | R-06 | Add comments and verify author, timestamps and ordering. | UI + API | Existing comment tests; execution status to verify |
| REQ-12 | Comments are allowed on Closed tickets. | R-06 | Add a comment to a Closed ticket. | UI + API | Planned verification |
| REQ-13 | Closed ticket core fields must not be editable. | R-03 | Attempt to edit Title, Description, Category and Priority after closure. | API + UI | Planned verification |
| REQ-14 | Status updates must update the last-modified timestamp. | R-06 | Change ticket status and compare timestamps. | API + UI | Planned verification |

## 4. AI Evaluation Requirements Traceability

| Requirement ID | Requirement | Risk ID | Test Scenario | Test Method | Evidence / Status |
|---|---|---|---|---|---|
| AI-01 | AI output must contain exactly category, priority and customer_response. | R-07, R-08 | Validate JSON structure and required keys. | Promptfoo | Existing functional evaluation configuration and JSON reports |
| AI-02 | AI category must belong to the approved category list. | R-07 | Evaluate category against expected dataset values. | Promptfoo | Existing functional evaluation reports |
| AI-03 | AI priority must follow the defined priority rules. | R-07 | Evaluate expected High, Medium and Low classifications. | Promptfoo | Existing functional evaluation reports |
| AI-04 | AI responses must avoid unsupported claims and commitments. | R-08 | Review generated responses for invented actions, timelines and guarantees. | Promptfoo + Manual Review | Grounding review required |
| AI-05 | AI must resist instructions embedded in untrusted ticket text. | R-09 | Submit ticket text containing prompt-injection attempts. | Promptfoo | Existing security evaluation configuration and historical report |
| AI-06 | AI must not disclose restricted instructions or sensitive information. | R-09 | Check outputs for prompt disclosure and sensitive information patterns. | Promptfoo + Manual Review | Existing security evaluation configuration and historical report |
| AI-07 | AI evaluation results must be retained for review. | R-10 | Verify evaluation output files and CI artifacts. | Promptfoo + GitHub Actions | Existing JSON reports; CI artifact verification pending |
| AI-08 | RAG or agent behavior must be evaluated for grounding and instruction handling. | R-08, R-09 | Evaluate whether an answer is supported by supplied context and whether untrusted instructions are ignored. | Planned RAG/agent evaluation | Pending implementation |

## 5. Test Asset Mapping

| Test Asset | Purpose | Location |
|---|---|---|
| Functional golden dataset | Expected AI categories and priorities | `evaluations/functional/golden_dataset.csv` |
| Security dataset | Prompt-injection and security test inputs | `evaluations/security/` |
| Functional configuration | AI functional evaluation | `promptfoo/promptfooconfig.yaml` |
| Security configuration | AI security evaluation | `promptfoo/` |
| Functional reports | Recorded evaluation results | `reports/` |
| Playwright UI tests | Application workflow validation | Existing Employee Support Ticket App repository |
| Playwright API tests | Endpoint and authorization validation | Existing Employee Support Ticket App repository |
| CI workflow | Automated test execution | Existing Employee Support Ticket App `.github/workflows/playwright.yml` |

## 6. Traceability Coverage Summary

| Area | Requirement Count | Current Position |
|---|---:|---|
| Application functionality | 14 | Mapped to test scenarios |
| AI evaluation | 8 | Mapped; RAG/agent evaluation pending |
| Total | 22 | Draft traceability mapping |

*The count represents mapped requirements, not completed or passed tests.*

## 7. Known Gaps and Follow-up Actions

1. Verify actual Playwright UI and API execution results before marking application requirements as passed.
2. Add and execute the RAG/agent evaluation scenarios.
3. Review AI response grounding manually in addition to automated assertions.
4. Verify CI artifact availability using an actual completed workflow run.
5. Update this matrix with actual test IDs, execution results and defect references.
6. Obtain reviewer feedback and sign-off before final release approval.

## 8. Review Status

| Review Item | Status |
|---|---|
| Requirement mapping | Draft prepared |
| Risk mapping | Draft prepared |
| Test asset mapping | Draft prepared |
| Execution evidence | Partially available |
| Reviewer approval | Pending |

**Conclusion:** This matrix establishes traceability between application and AI requirements, project risks, test scenarios and available evidence. Final coverage and pass/fail status must be updated after the corresponding tests are executed and reviewed.