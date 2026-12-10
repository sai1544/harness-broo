# Walkthrough Script: `ci_python_common_component_pipeline`
Unified Desktop (APM1081216), Harness project DIG/unified-desktop.
Template: `account.CI_Python_CommonComponent_Build_Pipeline` v1, from EHDS repo `harnessgol/elvh-ci-cd-templates`.
Time needed: about 5 to 7 minutes.

---

## 1. Opening (30 sec)

"The first pipeline built a deployable app as a container image. This one is for **shared Python code**, libraries that other apps import, such as common utilities or SDKs.

It doesn't build an image and doesn't deploy anything. It produces a Python package, a wheel (`.whl`) plus a source archive, and publishes it to **Artifactory**. Other apps then install it with `pip install`."

## 2. The flow (show this)

"It has three stages:

`Scan → Build & Package (test + publish) → SBOM`

Compared with the first pipeline, there's no Quay push, no image scan, no Git tag, no signing and no ProdCert, because there's no image to deploy."

## 3. Stage 1: Scan (1.5 min)

"This stage checks the source code. The four scans run **at the same time**:

| Scan | What it checks |
|---|---|
| Gitleaks | Passwords, tokens or keys committed in the code or Git history |
| Checkmarx SAST + SCA | Security bugs in our code, and known vulnerabilities in the libraries we use |
| Wiz (code scan) | Vulnerabilities in the repo's code and dependencies. Here Wiz scans the **source repo**, not an image |
| SonarQube | Code quality: bugs, code smells and duplication |

Before the scans, it records the exact commit and creates a release tag. Afterwards, **Evaluate Scan Failures** collects the results.

Same rule as the first pipeline: a scan fails when it finds a **critical** issue, but `ENFORCE_SECURITY_GATEWAY = false`, so findings are reported and the build continues."

**If asked "Why is Wiz here a code scan, when the first pipeline scans the image?":** "There's no image to scan here, so Wiz scans the source repository and its dependencies instead."

## 4. Stage 2: Build and Package (2 min)

"This stage tests the library, builds it and publishes it.

1. **Set up Python and dependencies**: it uses the approved golden Python image (`python3.12`) and installs packages from Artifactory using `requirements.txt`, `pyproject.toml` or `setup.py`.
2. **Run unit tests**: it runs `pytest` with code coverage and shows the results in Harness. At the moment a failing test doesn't stop the build.
3. **Build the package**: it builds a wheel and a source archive, using `pyproject.toml` (modern) or `setup.py` (legacy).
4. **Publish to Artifactory**: it uploads the package with `twine` to UD's PyPI repo:
   - `unified-pypi-releases` for normal versions
   - `unified-pypi-snapshots` if the version in `pyproject.toml` contains `SNAPSHOT`

For a `setup.py` project, or a `pyproject.toml` with a dynamic version, the pipeline sets the version itself in the form `YYYY.MMDD.HHMMSS`. Otherwise it keeps the version written in `pyproject.toml`."

## 5. Stage 3: SBOM (30 sec)

"Same as in the first pipeline. It exports the list of libraries and versions from the Checkmarx scan and stores it in Artifactory (`hrnsbom-generic`). It runs only if Checkmarx produced a scan ID, and it doesn't block the run."

## 6. Where to find the results (30 sec)

- **Harness run page, Security Tests tab**: findings from Gitleaks, Checkmarx, Wiz and SonarQube.
- **Harness run page, Tests tab**: unit test results.
- **Checkmarx One**: project `<APP_NAME>-policy`.
- **SonarQube**: project `unified-desktop_<APP_NAME>`, which also shows code coverage.
- **Artifactory**: the published package in `unified-pypi-releases` or `unified-pypi-snapshots`, and the SBOM in `hrnsbom-generic`.

## 7. Closing summary (30 sec)

| Stage | Question it answers |
|---|---|
| 1 Scan | Is the library's code safe and good quality? |
| 2 Build & Package | Do the tests run, and is the package published to Artifactory? |
| 3 SBOM | What's inside it? |

"The output is a versioned Python package in Artifactory, which other UD apps can install with `pip`."

---

## Run Pipeline inputs: what they are and where to get them

**What to say:** "There are many fields, but only 4 need filling in. The rest default from our project settings."

### A. Fill these in on every run (4)

| Input | What it is | Where to get it | UD example |
|---|---|---|---|
| Codebase connector | The Harness connection to Bitbucket | Choose `apm1081216_bitbucket` | `apm1081216_bitbucket` |
| Repository name | The library's Bitbucket repo | From the repo URL: `<PROJECT KEY>/<repo slug>` | `AIPOD/<lib-repo>` |
| Build type and branch | Which code to build | Choose **Git Branch** and enter the branch | `main` |
| `APP_NAME` | The library name. It also names the Sonar and Checkmarx projects | Agree it with the team, usually the package name. Lowercase, no spaces | `ud-common-utils` |

### B. Already filled, leave as is

| Input(s) | What it is | UD default |
|---|---|---|
| `ARTIFACT_PREFIX` | Prefix used for release naming | `release` |
| `PYTHON_VERSION` | Python version used for the build and Sonar | `python3.12` |
| `PIP_CONF_PATH` | pip settings file in the Harness File Store | `/ci_config/pip.conf` |
| `CHECKMARX_PROJECT_NAME` | Project name in Checkmarx | `<APP_NAME>-policy` |
| `SONARQUBE_PROJECT_KEY` / `SONAR_PROJECT_VERSION` | Project name and version in SonarQube | `unified-desktop_<APP_NAME>` / `<branch>-<run number>` |
| `CHECKMARX_DOMAIN`, `SONARQUBE_DOMAIN`, `JFROG_BASE_URL` | Tool URLs | Elevance Checkmarx, SonarQube and Artifactory URLs |
| `WIZ_*`, `CHECKMARX_ACCESS_*`, `SONARQUBE_ACCESS_TOKEN`, `ARTIFACTORY_SECRET_*` | **Names** of the Harness secrets holding tool credentials. They are not the credentials themselves | `apm1081216_wiz_id`, `apm1081216_checkmarx_token`, etc. |
| `K8S_CONNECTOR_REF`, `K8S_NAMESPACE`, `QUAY_CONNECTOR_REF` | Cluster, namespace and image-pull connector | `apm1081216_k8s_connector`, `pega-ud-devops`, `apm1081216_docker_prod` |
| `INFRA_TYPE`, `CA_BUNDLE_SOURCE`, `TLS_TEST_ENDPOINT` | Build pod profile and certificate settings | `standard`, `filestore`, SonarQube URL |
| `GITLEAKS_FULL_HISTORY` | Whether Gitleaks scans the whole Git history | `true`. Set `false` only for very large repos |
| `ARTIFACT_PROJECT_REPO` | Not used by the current template version. Leave it blank | blank |

**If asked "Why are secret fields shown?":** "They only hold the *name* of a Harness secret, so we could point to a different secret if needed. The actual credential values are never shown."

**Things to tell app teams** (requirements from the template):
- The repo needs a `pyproject.toml` or `setup.py`, otherwise the build fails.
- SonarQube expects the source code in `app/` and tests in `tests/`.
- Put `SNAPSHOT` in the version to publish to the snapshots repo instead of releases.
