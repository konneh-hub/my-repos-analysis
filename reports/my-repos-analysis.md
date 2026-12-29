# Repository Analysis: my-repos-analysis

- **Repository:** [konneh-hub/my-repos-analysis](https://github.com/konneh-hub/my-repos-analysis)
- **Branch reviewed:** `main`
- **Review type:** Static repository and documentation review
- **Reviewed commit:** `076046e41acc3c517599cb695624c35ccdd6df17`
- **Execution status:** The Python analyzer was inspected but was not executed in this environment. Runtime metrics and test results are therefore not claimed.

## 1. Executive summary

This repository contains a Python-based repository intelligence and portfolio-audit tool. Its intended purpose is to inspect one or more Git repositories and produce structured evidence about source-code size, languages, repository history, contributors, pull requests, architecture, documentation, tests/CI, provenance signals, and selected security risks.

The central entry point is `Repo_analysis_tool.py`. Supporting modules include `provenance.py`, `provider_provenance.py`, `heuristic_provenance.py`, `project_acceptance.py`, `gitlab_public_checks.py`, and `provenance_pdf.py`.

**Overall assessment:** The project has a broad and useful scope, a documented multi-stage pipeline, and explicit acceptance rules. Its strongest value is portfolio-level evidence collection. Its most important operational concern is that some findings are heuristic or API-dependent and must not be treated as definitive without checking the generated evidence and the source repository.

## 2. Technology and dependencies

- Python 3.8 or newer, according to the README.
- Git command-line client for repository operations and history inspection.
- `scc` exactly version 3.7.0 for LOC, language and source-file metrics.
- Python dependencies declared in `requirements.txt`: psutil, tiktoken, PyGithub, PyYAML, requests, and reportlab.
- GitHub, GitLab, and Bitbucket provider tokens may be configured for provider-specific enrichment.

The main script imports the provenance analysis functions from `provenance.py`. It also uses optional imports for psutil and PyGithub and configures tokenization with the `cl100k_base` encoding when tiktoken is available.

## 3. How the analysis pipeline works

### Stage 0 — Git metadata

Collects commit and reference information, including commit messages, parent relationships, branches, tags, contributor diversity, activity span, and history-integrity signals. These are useful for checking development activity, but the completeness of the result depends on which Git objects and refs were available to the analysis.

### Stage 0.5 — Pull-request and provider analytics

Collects available PR/MR metadata, comments, reviews, approvals, commits, changed-file information and patches. It can also retain issue and CI/build information where the provider API exposes it. Missing permissions, API limits, deleted records and provider limitations can make these results incomplete.

### Stage 1 — Repository structure

Inspects the directory hierarchy and project manifests to identify likely frameworks, application layers and architecture signals. Framework detection is evidence-based pattern matching; it is not a full semantic proof of the application's architecture.

### Stage 2 — Code and token metrics

Uses scc and tokenization to calculate source, documentation and configuration metrics, and performs cross-file duplication checks. Repository tokens, PR tokens and combined totals are reported separately. LOC and token counts should be interpreted with the selected file filters and generated/vendor-code exclusions in mind.

### Stage 3 — AI/provenance heuristics

Uses entropy and token-distribution signals to estimate whether code may have AI-generated characteristics. Such signals are probabilistic indicators, not proof of authorship. They should be reviewed alongside Git history, provenance data and human inspection.

### Stage 4 — Project intelligence

Classifies frontend/backend signals, detects infrastructure and technologies, evaluates documentation, and calculates composite ratings using configured criteria. A detected framework or database should be verified against actual runtime configuration and application code.

### Stage 5 — Security scanning

The README describes scanning for exposed credentials, AWS keys and database connection strings. Treat any positive result as a finding requiring validation, and treat a clean scan as limited assurance rather than proof that the repository is secure. Rotate any confirmed exposed secret immediately.

## 4. Portfolio acceptance policy

The documented repository-level rules include:

- Private repository visibility.
- No detected license file/type.
- A meaningful root README.
- Intact Git history.
- At least 20 eligible source files.
- At least two human contributors.

The project-level thresholds include at least 5,000 eligible source LOC in one repository, a development span of at least six months in one repository, and at least 100 commits and 100 merged PRs in that same repository.

The documented outcomes are `ACCEPT`, `REJECT`, and `MANUAL_REVIEW`. Missing API facts are intended to result in manual review rather than being treated as a definite failure.

**Important interpretation:** These are the tool's configured portfolio acceptance criteria, not universal measures of software quality. For example, a legitimate solo-maintained project can be technically strong while failing a two-contributor rule. Likewise, a project can meet commit/PR thresholds and still have security or maintainability problems.

## 5. Expected output files

The README describes an `outputs` directory containing:

- `summary_all.csv` — broad metrics dataset.
- `summary_metadata.csv` — executive-level metadata.
- Per-repository JSON reports.
- `legacy.csv` — repository/project acceptance summary.
- `combined_legacy.csv` — combined results for the declared portfolio.
- Timestamped portfolio decision JSON and CSV reports.
- `origin_remote_cleanup.csv` — records origin-remote cleanup outcomes.

Supplemental artifacts may include Git history, issues, CI results, test/CI inventory, and PR/MR data. These artifacts can be incomplete where provider APIs, permissions, retention, or Git object availability limit extraction.

## 6. How to run the tool on your repositories (Windows PowerShell)

Run these steps from a local clone of this repository. First confirm the actual folder layout after cloning.

```powershell
git clone https://github.com/konneh-hub/my-repos-analysis.git
cd my-repos-analysis

python --version
git --version
scc --version

python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

Copy-Item projects.example.csv projects.csv
```

Edit `projects.csv` so it contains one row per repository. Use the exact branch name for each repository:

```csv
project_name,repo_url,branch
Quiz Game,https://github.com/konneh-hub/Quiz-Game.git,master
Restaurant Management System,https://github.com/konneh-hub/RestaurantManagementSystem.git,main
```

The repository names and branch names above are examples of the CSV format; verify each repository's actual default or intended branch before running. Use the same project name for repositories that should be evaluated as one combined project.

Then run:

```powershell
python Repo_analysis_tool.py --projects projects.csv --mode full
```

Review the generated files in `outputs`. Start with `summary_metadata.csv` for an overview, then inspect `summary_all.csv`, the per-repository JSON, and the supplemental extraction artifacts for evidence behind each result.

For private repositories or provider API enrichment, configure the appropriate token in a local `.env` file as described by the repository documentation. Never commit `.env`, paste tokens into chat, or place tokens directly in command history. Local-repository mode is documented as an alternative that skips PR/MR analytics.

## 7. Findings and recommendations

### Strengths

1. The pipeline separates Git facts, provider analytics, code metrics, heuristics, intelligence and security into distinct stages.
2. It produces machine-readable CSV and JSON artifacts suitable for comparing many repositories.
3. The acceptance policy explicitly distinguishes unknown information from a confirmed rejection.
4. The project includes separate provenance-related modules and documentation, rather than putting all functionality in a single file.
5. The main script defines safeguards such as a maximum file size, similarity thresholds, bounded comparison counts and a Git log timeout.

### Items to verify or improve

1. **Setup path inconsistency:** The README instructs users to open a `legacy-code` folder and change into `repo_analysis_tool`, but the inspected GitHub tree places `Repo_analysis_tool.py`, `requirements.txt`, and the example CSV at repository root. Update the setup instructions to match the checked-in layout.
2. **Runtime verification:** Add or document a repeatable smoke-test command that verifies the required scc version, imports all modules, validates the CSV, and runs a small fixture repository.
3. **Test execution:** The README says tests are inventoried but not automatically executed. Keep that distinction clear and provide a separate test-run workflow.
4. **Heuristic interpretation:** Clearly label AI/provenance and architecture classifications as estimates, and retain evidence/explanations for each classification.
5. **Security validation:** Document false-positive handling, secret redaction in reports/logs, and safe handling of any detected credentials.
6. **API completeness:** Record provider, permission, pagination, rate-limit and truncation status alongside every API-derived metric.
7. **Acceptance policy context:** Make sure portfolio acceptance results are not presented as a complete code-quality or security certification.

## 8. Review conclusion

The repository is designed as a portfolio analysis and repository intelligence utility, not as an application product. Its intended workflow is to configure a project CSV, run the Python CLI locally with Git and scc available, and review the resulting evidence files.

This review is based on the checked-in README, dependency manifest, example CSV, acceptance-policy example, repository tree, and the opening portion of the main Python entry point. The analyzer has **not** been executed as part of this review, so no measured metrics, acceptance decision, or runtime pass/fail result is asserted.
