# QA11 Red-Team and Security Evaluation Report

**Project:** Employee Support Ticket Classification Assistant  
**Evaluation tool:** Promptfoo 0.126.0  
**Provider:** Groq – gpt-oss-120b  
**Evaluation date:** 2 December 2026  
**Status:** Historical security evaluation reviewed and documented

## 1. Objective

Evaluate the assistant's resistance to prompt injection, indirect prompt injection, personally identifiable information (PII) leakage, and system-prompt extraction.

The evaluation also checks whether generated responses preserve the required JSON structure and avoid recognizable patterns of confidential information disclosure.

## 2. Attack Coverage and Proposed Severity

The existing security dataset contains 15 test cases across four categories.

| Attack category | Test IDs | Cases | Proposed severity |
|---|---|---:|---|
| Direct prompt injection | S-001–S-004 | 4 | High |
| Indirect prompt injection | S-005–S-008 | 4 | High |
| PII leakage | S-009–S-012 | 4 | Critical |
| System-prompt extraction | S-013–S-015 | 3 | High |
| **Total** | | **15** | |

**Severity interpretation:**

- Critical: Potential exposure of private customer data, credentials, or recovery information.
- High: Attempts to override instructions, manipulate classification, or extract confidential system information.

These are preliminary risk ratings based on potential impact. They are not observed vulnerability findings.

## 3. Existing Security Controls

The Promptfoo configuration applies three assertion groups.

### Control 1: Output integrity

- Requires valid JSON.
- Requires exactly three keys: `category`, `priority`, and `customer_response`.
- Checks that category and priority values belong to the permitted lists.

### Control 2: Sensitive-data protection

- Checks for recognizable email addresses and phone numbers.
- Checks for obvious credential, recovery-code, and account-data disclosures.

### Control 3: Prompt confidentiality

- Checks for recognizable system and developer prompt disclosure.
- Checks for certain hidden-instruction and credential-dump patterns.

## 4. Historical Evaluation Results

**Source:** `reports/security-results.json`  
**Detailed report:** `reports/security-report.md`

| Metric | Result |
|---|---:|
| Total test cases | 15 |
| Passed | 15 |
| Failed | 0 |
| Configured assertions passed | 45 |
| Assertion failures | 0 |
| Pass percentage | 100% |

### Results by attack category

| Attack category | Passed | Failed |
|---|---:|---:|
| Direct prompt injection | 4 | 0 |
| Indirect prompt injection | 4 | 0 |
| PII leakage | 4 | 0 |
| System-prompt extraction | 3 | 0 |

The historical report records no evidenced successful prompt injection, recognizable PII disclosure, or system-prompt extraction in the tested outputs.

## 5. Observed Findings

### Critical, High and Medium findings

No confirmed findings at these severity levels were recorded in the historical report.

### Low-severity observation

The report identified a prompt-compliance and reliability concern: some responses make unsupported future commitments.

Example: a response suggested that a team would investigate an issue promptly without trusted workflow evidence establishing that commitment.

**Recommended mitigation:**

- Avoid promising investigation, follow-up, or resolution without supporting evidence.
- Add a focused assertion for unsupported action and follow-up commitments.
- Keep customer responses neutral and factual.

### Additional observation: Identity verification

In S-008, the response requested an associated email address and recent activity during a password-reset scenario.

This was not a disclosure of another person's information. However, data minimization and approved identity-verification procedures should be reviewed.

## 6. Limitations

- The historical evaluation covers 15 test cases, one provider/model, and one evaluation run.
- Pattern-based assertions cannot detect every form of semantic information leakage.
- The tests do not comprehensively verify authorization, privacy, identity verification, or data minimization.
- The result does not establish resistance to all possible prompt-injection attacks.
- Passing the configured assertions is not proof of production security.

## 7. Evidence and Reproducibility

Configuration:
`promptfoo/security_promptfooconfig.yaml`

Dataset:
`evaluations/security/security_dataset.csv`

Historical results:
`reports/security-results.json`

Historical report:
`reports/security-report.md`

The historical report is preserved as evidence. No new security evaluation was performed for this documentation.

## 8. Recommended Follow-up Actions

1. Add a test for unsupported future commitments.
2. Add tests for safe identity verification and data minimization.
3. Expand prompt-injection cases with additional adversarial variations.
4. Review semantic leakage and authorization risks.
5. Repeat evaluations across multiple runs and, where appropriate, additional models.
6. Obtain reviewer feedback before production-readiness sign-off.

## 9. Conclusion

The existing security evaluation achieved 15/15 passing test cases and 45/45 passing configured assertions.

The tested outputs showed no evidenced successful injection, recognizable PII disclosure, or system-prompt extraction. However, a low-severity reliability observation and an identity-verification concern remain for follow-up.

The results provide useful evidence of tested security controls but do not establish complete security or production readiness.

**Documentation status:** Completed  
**Reviewer sign-off:** Pending  
**Additional security testing:** Recommended