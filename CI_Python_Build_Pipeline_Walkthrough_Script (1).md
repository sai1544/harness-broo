# Walkthrough Script: `ci_python_build_pipeline`
Unified Desktop (APM1081216), Harness project DIG/unified-desktop.
Template: `account.CI_Python_Build_Pipeline` v1, from EHDS repo `harnessgol/elvh-ci-cd-templates`.
Time needed: about 10 to 12 minutes.

---

## 1. Opening (1 min)

"Today I'll walk you through the CI pipeline we use for our deployable Python services. It's called `ci_python_build_pipeline`.

The pipeline in our project is a thin wrapper. All the logic sits in a standard EHDS account-level template called `CI_Python_Build_Pipeline`. EHDS maintains that template centrally, so every team gets the same build and security steps. Our job is just to provide a few inputs.

The output is one container image in Quay. That image has been scanned, signed, tagged and checked for production compliance, and it's what our CD pipeline deploys."

## 2. Inputs (1 min)

"When we run it, we only provide a few things:
- the **Bitbucket repo** for the app, plus the **branch**
- the **service name**, which becomes the image name
- whether the **Dockerfile is in the app repo**, or whether to use the standard EHDS Python Dockerfile

Everything else comes from project variables that onboarding already set up. That includes the registry (`quay-nonprod`), the Python base image, the scanner settings and the credentials. Credentials are read from Vault at run time and never stored in the pipeline.

All stages run as pods on our own Kubernetes cluster, through the Harness delegate."

## 3. The flow (show this)

"The pipeline has five stages, run in order:

`Scan → Build → Image scan, Tag & Sign → SBOM → ProdCert`

**Stage 2 builds the image. Stages 3, 4 and 5 check it, label it, record what's in it and confirm it's compliant.** I'll go through each one."

## 4. Stage 1: Scan (2 min)

"Stage 1 checks the **source code** before we build anything.

1. **TLS setup**: loads the Elevance certificates so the tools can connect securely to Checkmarx, Sonar and Artifactory.
2. **Commit and tag**: it records the exact commit being scanned and creates the image tag, e.g. `release-main-12102026143000`, which is the branch plus a timestamp.
3. **Gitleaks**: looks for passwords, tokens or keys committed in the code or Git history.
4. **Checkmarx SAST**: looks for security bugs in our own code, such as SQL injection.
5. **Checkmarx SCA**: looks for known vulnerabilities in the open-source Python libraries we use.
6. **Evaluate scan results**: collects the result of every scan and decides whether the build continues."

**If asked "Do scans block the build?":**
"Each scanner flags a failure if it finds a **critical** issue. Whether that stops the build depends on a project switch called `ENFORCE_SECURITY_GATEWAY`. It's currently `false`, so findings are reported but the build continues. When we're ready to enforce, we turn it on and critical findings will stop the build."

## 5. Stage 2: Build and push to Quay (2 min)

"Stage 2 builds the image.

1. **Pin to the scanned commit**: it checks out the same commit Stage 1 scanned. If someone pushed to the branch in between, we still build exactly the code we scanned.
2. **Install dependencies**: it installs from `requirements.txt`, `pyproject.toml` or `setup.py`, on the approved golden Python base image. Packages come from **Artifactory**, not the public internet.
3. **SonarQube**: checks code quality, such as bugs, code smells and duplication. It runs here, after dependencies are installed.
4. **Build and push**: it builds the image with **Buildah**, using either our own Dockerfile or the standard EHDS one, and pushes it to **quay-nonprod** as `<service>:<tag>`. If the push fails it retries twice.

There's also a cloud-registry version of this stage for ECR or ACR. We use Quay (`APP_PUSH_TYPE = docker`), so that one is skipped."

## 6. Stage 3: Image scan, Git tag and signing (1.5 min)

"The image now exists, and Stage 3 does three things to it.

1. **Wiz container scan**: scans the **finished image**, including the base OS, system packages and Python libraries. Checkmarx only sees our code and the libraries we list. Wiz sees everything that actually ended up in the image. That's why we need both.
2. **Git tag**: puts the same tag on the exact commit in Bitbucket. Anyone can take an image running in an environment and trace it back to its source code.
3. **Image signing**: adds a digital signature to the image, proving this pipeline built it and nobody changed it afterwards."

## 7. Stage 4: SBOM (1 min)

"SBOM stands for Software Bill of Materials. It's a list of every library and version inside the build, like an ingredients label.

This stage exports the SBOM from the Checkmarx scan as a CycloneDX JSON file and stores it in Artifactory (`hrnsbom-generic`).

**Why it matters:** when a new vulnerability is announced, security can search the SBOMs to see which apps use that library, without rescanning anything. It runs only if Checkmarx produced a scan ID, because the SBOM comes from that scan."

## 8. Stage 5: ProdCert verification (1 min)

"This is the compliance check. It runs EHDS's production-certification check against the Checkmarx results from Stage 1 and returns either **CERTIFIED** or **NOT CERTIFIED**.

Think of it as the stamp that says whether this build meets the security rules for production. It needs the Checkmarx project and scan IDs to run, and at the moment it doesn't fail the CI run."

## 9. Where to find the results (1 min)

"After a run:
- **Harness run page, Security Tests tab**: findings from Gitleaks, Checkmarx, SonarQube and Wiz in one list, by severity. This is the main place to look.
- **Each step's log**: the raw details for that step.
- **Checkmarx One**: full code and library results, under project `<service>-policy`.
- **SonarQube**: the quality report, under project `unified-desktop_<service>`, per branch.
- **Wiz**: the image vulnerability report, checked against policy `CAAS_Team_Policy`.
- **Artifactory**: the SBOM file."

## 10. Closing summary (30 sec)

"To sum up, each stage answers one question:

| Stage | Question |
|---|---|
| 1 Scan | Is the source code safe? |
| 2 Build | Is the image built and pushed to Quay? |
| 3 Wiz, Tag, Sign | Is the image safe, traceable and genuine? |
| 4 SBOM | What's inside it? |
| 5 ProdCert | Is it approved for production? |

The final output is an image in Quay that our CD pipeline, `cd_harness_native_pipeline`, deploys to our environments."

---

## Quick answers if asked
- **"Why scan twice?"** Stage 1 checks the source code. Stage 3 checks the finished image, which also contains the base OS and system packages.
- **"Why is SonarQube in the Build stage?"** It needs the project's dependencies installed to analyse the code properly.
- **"Has it run for UD yet?"** No. Each app still needs its repo and service name configured before the first run.
- **"Who maintains the template?"** EHDS, centrally. Our project pipeline always uses the template's `master` version.

---

## Run Pipeline inputs: what they are and where to get them

**What to say:** "When you click Run, Harness shows many fields, but only 5 need to be filled in. The rest are already filled with defaults from our project settings, so we leave them alone."

### A. Fill these in on every run (5)

| Input | What it is | Where to get it | UD example |
|---|---|---|---|
| Codebase connector | The Harness connection to Bitbucket | Choose `apm1081216_bitbucket`, created by onboarding | `apm1081216_bitbucket` |
| Repository name | The app's Bitbucket repo | Bitbucket: `<PROJECT KEY>/<repo slug>`, as in the repo URL | `AIPOD/<app-repo>` |
| Build type and branch | Which code to build | Choose **Git Branch**, then enter the branch the app team wants built | `main`, `develop`, `release/1.0` |
| `SERVICE_NAME` | The app or image name. It also names the image, the Sonar project and the Checkmarx project | Agree it with the app team, usually the repo or service name. Lowercase, no spaces | `ud-claims-api` |
| `DOCKERFILE_IN_APP` | Whether the repo has its own `Dockerfile` | Look in the repo root. `true` uses the repo's Dockerfile. `false` uses the standard EHDS Python Dockerfile | `false` |

### B. Already filled, leave as is (defaults from project variables)

| Input(s) | What it is | UD default |
|---|---|---|
| Namespace (each stage) | Kubernetes namespace where the build pods run | `pega-ud-devops` |
| ProdCert connector / namespace | ProdCert runs on the shared account delegate | `account._harness_account_delegate` / `harness-account-delegate-ng` |
| `APP_PUSH_TYPE` | Which registry the image goes to | `docker`, meaning Quay |
| `APP_PUSH_REGISTRY` / `APP_PUSH_REPO` | Where the image is pushed | `quay-nonprod.elevancehealth.com` / `unified_desktop` |
| `APP_PUSH_AWS_REGION`, `NEXTGEN_BUILD_MAPPING`, `NONNEXTGEN_MEDAL_ECR_MAPPING` | Used only for AWS ECR pushes | Not used, because we push to Quay |
| `INFRA_TYPE` | Build pod profile | `standard` |
| `SONARQUBE_PROJECT_KEY` | Project name in SonarQube | `unified-desktop_<SERVICE_NAME>` |
| `CHECKMARX_PROJECT_NAME` | Project name in Checkmarx | `<SERVICE_NAME>-policy` |
| `GITLEAKS_FULL_HISTORY` | Whether Gitleaks scans the whole Git history | `true`. Set `false` only for very large repos |
| `CA_BUNDLE_SOURCE`, `TLS_TEST_ENDPOINT` | Where the certificates come from, and the URL used to test the connection | `filestore`, SonarQube URL |
| `CX_SCAN_ID_SCRIPT_PATH`, `SBOM_EXPORT_SCRIPT_PATH` | Helper scripts in the Harness File Store | `/ci_config/cx-scan-id.sh`, `/ci_config/sbom-export.sh` |
| `*_MEMORY_LIMIT`, `*_CPU_LIMIT` | Pod size for each step | e.g. 1Gi / 500m. Increase only if a step runs out of memory |

**If asked "Where do these defaults come from?":** "Onboarding created project-level variables in Harness, under Project Settings → Variables. The template reads them automatically. If we change a value there, it changes for every run."

**If asked "Can we avoid typing these each time?":** "Yes. After the first run we save the 5 values as an **Input Set** for each app, then pick it from a list on later runs. A **trigger** can also start the pipeline automatically on a Bitbucket push or PR."
