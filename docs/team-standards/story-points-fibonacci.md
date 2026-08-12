# Story Point Estimation Guide — Automation / Pipeline / Costpoint Team

## Fibonacci Scale

| Points | Size | Typical Work |
|--------|------|-------------|
| **1** | Trivial | Update a single variable, credential, or config value; fix a typo in a pipeline step |
| **2** | Small | Add/modify one Ansible task or role; update an existing GitHub Actions step; minor Jenkins stage tweak |
| **3** | Moderate-Small | New Ansible role (1–3 tasks); add a new workflow trigger; update a Jenkinsfile stage with testing |
| **5** | Medium | New Ansible playbook (single purpose); new GitHub Actions workflow end-to-end; Jenkins pipeline with approval gate |
| **8** | Large | Multi-role Ansible playbook; Costpoint API call integrated into a pipeline; cross-repo workflow with secrets handling |
| **13** | Very Large | Full automation for a Costpoint operation (e.g., invoice processing, job cost export); shared Jenkins library component; parameterized reusable workflow |
| **21** | Epic — split it | End-to-end pipeline from scratch across multiple systems; new Costpoint integration domain; likely needs breakdown |

---

## Point Descriptions

### 1 — Trivial
A well-understood, isolated change with no risk of side effects. The team member knows exactly what to touch, no research is needed, and testing is a quick sanity check. Can typically be completed and reviewed in under an hour.

### 2 — Small
A straightforward change slightly larger than a one-liner — still low risk and well-understood, but may involve modifying a few related files or validating behavior in a pipeline run. Minimal coordination needed; one person owns it start to finish.

### 3 — Moderate-Small
A contained piece of new work with a clear scope. Some thought is required around structure or dependencies, but the approach is known before work begins. Likely needs a test run in a dev or staging environment before merging.

### 5 — Medium
A meaningful unit of automation work that spans multiple files or systems. The approach is understood but may surface minor unknowns during implementation. Requires peer review, a successful pipeline execution, and possibly coordination with another team or environment.

### 8 — Large
Significant effort involving multiple moving parts — integrations, conditional logic, secrets handling, or Costpoint-specific behavior. Expect some discovery work, environment validation, and a thorough review cycle. Risk of rework is real if assumptions aren't confirmed early.

### 13 — Very Large
Complex, high-effort work that touches multiple systems or introduces a new automation pattern. Requires upfront design discussion, staged testing, and close collaboration. High likelihood of uncovering blockers mid-sprint. Consider breaking into smaller stories if possible.

### 21 — Epic (Must Be Split)
Too large and uncertain to commit to in a single sprint. Scope is not well-defined enough to estimate accurately, and hidden dependencies are likely. This is a planning signal — decompose into smaller stories before bringing it into a sprint.

---

## Calibration Tips

- **Costpoint complexity** adds +3–5 points — API quirks, environment parity, and data validation are non-trivial
- **Testing/validation overhead** (dry-run, staging env, rollback plan) often bumps an 8 → 13
- **Secrets/compliance work** (vault, RBAC, audit trail) is rarely a 1 — treat it as at least a 3 on its own
- Anything estimated at **21 should be decomposed** before sprint planning — it almost always reveals hidden dependencies

---

## Reference Anchors

Use these examples to calibrate your team during planning poker.

| Example Task | Points |
|-------------|--------|
| Add a `when:` condition to an existing Ansible task | 1 |
| New GitHub Actions job to lint Ansible roles | 3 |
| Jenkins pipeline: build → test → deploy with approval gate | 5 |
| Ansible playbook to automate Costpoint timesheet export | 8 |
| Full CI/CD for a new Costpoint module with rollback | 13 |

---

## General Rules

- If two people's estimates are more than one Fibonacci step apart, discuss before re-voting
- A **21 is a signal to decompose**, not a valid sprint commitment
- When unsure between two values, **take the higher one**
- New integrations with Costpoint always start at **8 minimum** until the team has established patterns
