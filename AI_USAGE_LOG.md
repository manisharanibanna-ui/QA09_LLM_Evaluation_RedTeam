# AI Usage Log – QA11 Capstone

## 1. Purpose

This log records how AI assistance was used during the QA11 capstone. AI-generated suggestions were reviewed and checked by the project author before inclusion.

## 2. AI Assistance Record

| Activity | AI assistance | Human review and verification |
|---|---|---|
| Risk-based test planning | Helped structure risks, priorities and test coverage | Reviewed risk descriptions and documented the test plan |
| Requirements traceability | Helped organize requirements and test mappings | Reviewed the traceability document |
| UI/API test strategy | Helped document the existing Playwright and API testing approach | Kept the application repository separate and reviewed the documented test assets |
| Functional evaluation | Assisted with prompt refinement and evaluation assertions | Ran Promptfoo evaluations and reviewed recorded results |
| RAG evaluation | Assisted with test-case design, prompt refinement and assertion improvements | Reviewed failures and reran the refined evaluation |
| Red-team evaluation | Assisted with attack-category organization and severity documentation | Reviewed the historical security report and distinguished potential risks from observed findings |
| CI automation | Assisted with GitHub Actions workflow configuration | Saved the workflow and locally validated the Promptfoo configurations |
| Documentation | Assisted with README, reports and project documentation | Reviewed and saved the project documents |

## 3. Tools Used

- ChatGPT for planning, explanations, drafting and troubleshooting.
- Promptfoo for LLM evaluation.
- Groq API provider for model-based evaluations.
- Visual Studio Code and Windows PowerShell for project work.
- Git and GitHub for version control and CI workflow management.
- Playwright for the existing UI and API testing project.

## 4. Human Oversight

The project author remained responsible for:
- Reviewing AI-generated prompts, test cases and documentation.
- Running evaluation commands and checking actual outputs.
- Correcting test assertions when they did not match intended behavior.
- Reviewing security observations and documenting limitations.
- Avoiding the inclusion of API keys and credentials in source files.
- Distinguishing recorded results from proposed or unverified outcomes.

## 5. Verification Evidence

Recorded evaluation results:

- Functional evaluation: 10/10 passed after refinement.
- RAG evaluation: 5/5 passed after refinement.
- Historical security evaluation: 15/15 passed.

All three Promptfoo configurations were locally validated.

The latest GitHub Actions execution, artifact availability and reviewer sign-off must be added after those checks actually occur.

## 6. Limitations

AI-generated content can contain errors, omissions or unsupported assumptions. Human review and actual test execution are required.

Passing evaluation cases do not guarantee complete model safety, factual accuracy or production readiness.

## 7. Conclusion

AI assistance supported the planning, implementation, troubleshooting and documentation of this QA capstone. The project author reviewed the work and used recorded tool outputs as evidence for completed evaluations.
## Project Repository

GitHub: https://github.com/manisharanibanna-ui/QA09_LLM_Evaluation_RedTeam