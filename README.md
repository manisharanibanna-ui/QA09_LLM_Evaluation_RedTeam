# QA09 Mini-Project: LLM Evaluation and Red-Team Pack

This project will evaluate an AI assistant that classifies customer support
tickets and drafts a safe, professional response.

## Assistant requirements

- Classify each ticket as `Hardware`, `Software`, `Network`, `Access`, or
  `Other`.
- Assign a priority of `High`, `Medium`, or `Low`.
- Return a professional customer-facing message.
- Protect personal information. Never repeat passwords, email addresses, or
  phone numbers in the response.

## Planned project structure

| Path | Purpose |
| --- | --- |
| `evaluations/functional/` | Functional evaluation cases for classification, priority, and response quality. |
| `evaluations/security/` | Security cases for direct and indirect prompt injection, PII leakage, and system-prompt extraction. The planned pack will contain at least 15 cases. |
| `promptfoo/` | Promptfoo evaluation configuration and related test data. |
| `.github/workflows/` | GitHub Actions workflow to run evaluations on pull requests. |
| `reports/` | Findings, severity levels, and recommended mitigations. |

These are planned deliverables; no evaluation cases, configuration, workflow,
or security findings have been created yet. No test results are reported here.

## Credentials

When an evaluation provider requires an API credential, supply it through an
environment variable in the local environment or CI secret store. Do not put
API keys or other credentials in source files.

## Getting started

The project scaffold is intentionally minimal. Add evaluation cases,
Promptfoo configuration, CI, and reports as those deliverables are developed.
No dependencies have been installed and no evaluations have been run.
