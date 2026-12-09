# Unified Desktop (APM1081216) – Python CI/CD Pipelines Walkthrough

Harness project: **DIG / unified-desktop (APM1081216)**
Template source: account-level EHDS templates in `harnessgol/elvh-ci-cd-templates` (version v1, branch `master`)
Pipeline YAMLs: `UDINFRA/apm1081216-gitexperience-repo` (Code Source = "Repository")

---

## 1. Big picture (1 minute)

- **Template** = the standard pipeline logic owned by EHDS at account level. Same for every APM.
- **Pipeline** = our project's copy that points at the template and only exposes inputs (repo, service name, etc.).
- Onboarding created the pipelines; project variables (Quay, Vault, Sonar, Checkmarx, namespaces) are pre-filled, so teams supply only app-specific inputs.

```
Python app repo (AIPOD) ──> CI pipeline ──> image in Quay ──> CD pipeline ──> EKS namespace (dev/sit/uat/perf)
                                              (Helm charts from UDINFRA)
```

| Pipeline | Template | Used for |
|---|---|---|
| `ci_python_build_pipeline` | `account.CI_Python_Build_Pipeline` | Deployable Python service (container image) |
| `ci_python_common_component_pipeline` | `account.CI_Python_CommonComponent_Build_Pipeline` | Shared Python library/package (published to Artifactory, not deployed) |
| `cd_harness_native_pipeline` | `account.CD_harness_native_pipeline` | Deploys the CI image to an environment with Helm (Kubernetes rolling deploy) |

---

## 2. `ci_python_build_pipeline` – deployable service

| # | Stage | What happens |
|---|---|---|
| 1 | **Scan** | TLS/CA setup → generate image tag `release-<branch>-<timestamp>` and record the commit SHA → **Gitleaks** (secret scan) + **Checkmarx One** (SAST/SCA) → *Evaluate_Scan_Failures* (fails the run only if the security gate is enforced) |
| 2 | **Build_Quay** (runs when `APP_PUSH_TYPE = docker`, our default) | Re-clone pinned to the scanned commit → install Python deps → **SonarQube** → build with Buildah and push image to **quay-nonprod** |
| 2b | Build_Cloud_Registry (only when push type = `ecr`/`acr`) | Same, but pushes to AWS ECR / Azure ACR + Wiz scan. Not used by UD today. |
| 3 | **wiz_git_tag** | **Wiz container scan** of the image → **Git tag** the commit with the image tag → **artifact signing** (cosign / SCS) |
| 4 | **SBOM** | Exports SBOM from Checkmarx and stores it in Artifactory (`hrnsbom-generic`) |
| 5 | **ProdCert_Verification** | Runs the EHDS prod-cert check (ASP_SOP_015) against the build evidence |

**Inputs at run time (the only things a team fills in):**
- Codebase: Bitbucket connector, repo name (`AIPOD/<repo>`), branch
- `SERVICE_NAME` – app/image name
- `DOCKERFILE_IN_APP` – `true` = use the app's own Dockerfile; `false` = use the standard EHDS Python Dockerfile (`/ci_config/python-dockerfile`)
- Optional: `APP_PUSH_TYPE` (default `docker`), `SONARQUBE_PROJECT_KEY` (default `unified-desktop_<SERVICE_NAME>`)

**Already set by onboarding (project variables):** Python base image (`ubi8-python-image-with-certs`), Quay registry, Vault paths for Quay/Bitbucket, Sonar/Checkmarx/Wiz URLs, `ENFORCE_SECURITY_GATEWAY = false`, `INFRA_TYPE = standard`.

---

## 3. `ci_python_common_component_pipeline` – shared library

| # | Stage | What happens |
|---|---|---|
| 1 | **Scan** | TLS setup → tag/commit → in parallel: **Gitleaks**, **Wiz SAST**, **Checkmarx One**, **SonarQube** → evaluate scan results |
| 2 | **Build_and_Package** | Python env setup (pip.conf) → build the package → publish to **Artifactory** (prefix `release`, project key `unified`) |
| 3 | **SBOM** | SBOM export to Artifactory |

**Inputs:** connector, repo, branch, `APP_NAME`; optionally `ARTIFACT_PREFIX`, `PYTHON_VERSION`.
**Key difference vs service pipeline:** no Docker image, no deploy – output is a package other apps install.

---

## 4. `cd_harness_native_pipeline` – deploy

Single **Deploy** stage (Kubernetes deployment type):

| Step | What happens |
|---|---|
| **Promote_Image** | Copies the image (Buildah) to the registry mapped to the target namespace, e.g. promote from build repo to the env repo |
| **Rollout Deployment** | Kubernetes rolling deploy using the app's Helm chart + values from `unified-desktop-helm-charts-<medal>` (UDINFRA) |
| **ZAP Security Scan** | Only when `UIappFlag = true` – DAST scan of the app URL |
| **Rollback** | Automatic rollback of the rolling deploy if the stage fails |

**Inputs:** Service (Harness service = app's chart + image), Environment (e.g. SIT/UAT/PERF), Infrastructure definition (cluster + namespace), `appUrl`, `UIappFlag`.

**Namespaces configured:** Silver → `pega-ud-dev`, `pega-ud-sit`; Gold → `pega-ud-uat`, `pega-ud-perf`, `pega-ud-ai`.

---

## 5. What's needed to onboard one Python app

1. Repo in `AIPOD` with source (and Dockerfile if `DOCKERFILE_IN_APP=true`).
2. Run `ci_python_build_pipeline` with repo + `SERVICE_NAME` → image in Quay.
3. Create Harness **Service** (chart from the Helm charts repo, artifact = the Quay image) and **Environment / Infrastructure** (namespace).
4. Run `cd_harness_native_pipeline` with service, env, `appUrl`.
5. Optional: add a trigger on the repo so CI runs on push/PR, and chain CI → CD.

---

## 6. Suggested demo flow (10–15 min)

1. Pipelines page → show Code Source "Repository" vs "Inline" (Python = Git-backed templates, Pega = custom inline).
2. Open `ci_python_build_pipeline` → Pipeline Studio → show it is a template reference with few inputs.
3. Click the template link → walk the stages in section 2.
4. Show the "Run" form → inputs a team fills.
5. Open `cd_harness_native_pipeline` → show Deploy stage steps and rollback.
6. Show the Helm charts repo in UDINFRA (where app values live).
7. Close with section 5 (what each app team must provide).

---

## 7. Likely questions

| Question | Answer |
|---|---|
| Can we change the stages? | Not in the template (EHDS-owned). Changes go through EHDS, or the project can override inputs/variables. |
| Why have none of them run? | Onboarding only provisions them. They run once each app supplies repo/service details. |
| Where does the image go? | `quay-nonprod.elevancehealth.com` (push type `docker`). |
| Does a scan failure block the build? | Not today – `ENFORCE_SECURITY_GATEWAY = false`. Results are still reported. |
| Own Dockerfile? | Set `DOCKERFILE_IN_APP = true`; otherwise the standard Python Dockerfile is used. |
| How is Pega different? | Pega uses separate inline pipelines (`BUILD_AND_SIT_ENV_Deployment`, `udcs_eks_*`) – not part of these templates. |
| Who updates templates? | EHDS / Harness platform team; the pipeline picks up template updates automatically (version v1, `master`). |
