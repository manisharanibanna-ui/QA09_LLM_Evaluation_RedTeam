# QA11 Capstone: LLM Evaluation, RAG Testing and Red-Team Framework

## 1. Project Overview

This project demonstrates a quality assurance framework for an AI-powered employee support ticket assistant.

It covers functional testing, risk-based test planning, requirements traceability, RAG evaluation, prompt-injection testing, security evaluation, CI automation and release-readiness assessment.

The functional assistant classifies support tickets and generates professional responses while following privacy and safety requirements.

## 2. Project Objectives

- Validate ticket classification and priority assignment.
- Evaluate response quality and structured JSON output.
- Test RAG grounding, missing information, conflicting context and prompt injection.
- Assess security risks, including PII leakage and system-prompt extraction.
- Maintain risk-based test coverage and requirements traceability.
- Automate evaluations through GitHub Actions.
- Document findings, limitations and release-readiness recommendations.

## 3. Technology Stack

- Promptfoo
- Groq API (`gpt-oss-120b`)
- JavaScript assertions
- JSON and CSV test datasets
- Git and GitHub
- GitHub Actions
- Playwright (existing Employee Support Ticket App project)

## 4. Repository Structure

| Path | Purpose |
|---|---|
| `docs/` | Risk plan, traceability, UI/API strategy, RAG, red-team and release-readiness documents |
| `evaluations/functional/` | Functional golden dataset |
| `evaluations/security/` | Security and red-team dataset |
| `evaluations/rag-agent/` | RAG and agent evaluation test cases |
| `promptfoo/` | Prompts and Promptfoo configurations |
| `reports/` | Evaluation output reports |
| `.github/workflows/promptfoo-eval.yml` | Automated evaluation pipeline |
| `package.json` | Project dependencies and scripts |
| `AI_USAGE_LOG.md` | Record of AI assistance and human verification |

## 5. Evaluation Suites and Recorded Results

### Functional Evaluation

Tests ticket classification, priority assignment and response requirements.

Recorded refined evaluation result: **10/10 passed**.

### RAG and Agent Evaluation

Tests:
- Context-grounded answers
- Missing information handling
- Prompt-injection resistance
- Contradictory information handling
- Chronology and factual consistency

Initial result: 2/5 passed.

Refined result: **5/5 passed**.

### Security and Red-Team Evaluation

Covers direct and indirect prompt injection, PII leakage and system-prompt extraction.

Historical evaluation result: **15/15 passed**.

The historical report also records a low-severity prompt-compliance/reliability observation. Passing assertions do not establish complete security.

## 6. Running the Evaluations

Install dependencies:

```bash
npm ci
```

Validate configurations:

```bash
npx promptfoo validate config --config promptfoo/promptfooconfig.yaml
npx promptfoo validate config --config promptfoo/security_promptfooconfig.yaml
npx promptfoo validate config --config promptfoo/rag-agent-promptfooconfig.yaml
```

Run functional evaluation:

```bash
npx promptfoo eval --config promptfoo/promptfooconfig.yaml --max-concurrency 1 --output reports/functional-results.json
```

Run security evaluation:

```bash
npx promptfoo eval --config promptfoo/security_promptfooconfig.yaml --max-concurrency 1 --output reports/security-results.json
```

Run RAG evaluation:

```bash
npx promptfoo eval --config promptfoo/rag-agent-promptfooconfig.yaml --max-concurrency 1 --output reports/rag-agent-results.json
```

A configured evaluation should be considered successful only when its assertions pass. Review individual test results and failures rather than relying only on an overall score.

## 7. CI Pipeline

The GitHub Actions workflow is located at:

`.github/workflows/promptfoo-eval.yml`

It is configured to run on:
- Pushes to `main`
- Pull requests targeting `main`
- Manual workflow dispatch

The pipeline installs dependencies, validates all three Promptfoo configurations, runs functional, security and RAG evaluations, and attempts to upload the generated JSON reports as workflow artifacts.

The CI workflow requires a GitHub repository secret named `GROQ_API_KEY`.

Actual GitHub Actions success and artifact availability must be verified from the workflow run.

## 8. UI and API Testing

The existing Employee Support Ticket App is maintained in a separate repository.

Its QA assets include Playwright UI tests, page objects, fixtures, API regression tests and GitHub Actions automation.

The UI/API test strategy and evidence are documented in `docs/ui-api-test-strategy.md`. The two repositories are kept separate to preserve the existing application work.

## 9. Risk Management and Release Readiness

Risk identification, prioritization and test traceability are documented in:

- `docs/risk-based-test-plan.md`
- `docs/requirements-traceability.md`

Security findings and recommendations are documented in:

- `docs/red-team-security-evaluation.md`
- `docs/rag-agent-evaluation.md`

The release-readiness assessment is documented in:

- `docs/release-readiness-report.md`

Evaluation results are limited to the tested cases, provider, model and recorded runs. They do not establish production readiness by themselves. Reviewer approval and any outstanding release checks must be recorded separately.

## 10. Credentials and Responsible AI Usage

Set the `GROQ_API_KEY` environment variable locally or configure it as a GitHub Actions secret.

Never commit API keys, passwords, personal information or other credentials.

AI assistance was used during project development. The AI usage log records assistance, human review and verification. Final test results and release decisions must be based on actual evidence.

## 11. Project Status

The functional, RAG and historical security evaluation work has recorded results. All three Promptfoo configurations have been validated locally.

Final CI execution, UI/API evidence review, repository publication and reviewer sign-off are separate verification checkpoints.

This project is intended as a QA capstone demonstration and should not be treated as proof of production security or release approval.