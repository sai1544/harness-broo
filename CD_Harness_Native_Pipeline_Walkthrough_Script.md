# Walkthrough Script: `cd_harness_native_pipeline`
Unified Desktop (APM1081216), Harness project DIG/unified-desktop.
Template: `account.CD_harness_native_pipeline` v1, from EHDS repo `harnessgol/elvh-ci-cd-templates`.
Time needed: about 5 to 7 minutes.

---

## 1. Opening (30 sec)

"The CI pipeline built the image and pushed it to Quay. This pipeline **deploys** that image to a Kubernetes namespace on our EKS clusters.

It uses Harness's built-in Kubernetes deployment, which is why it's called 'native'. There's no ArgoCD in this flow: Harness renders our Helm chart and applies it to the cluster itself."

## 2. The building blocks (1 min)

"A CD run always combines three things:

| Building block | What it is | In UD |
|---|---|---|
| **Service** | *What* we deploy: the app's Helm chart and its image | Created once per app. None exist yet for the Python apps |
| **Environment** | *Which stage of the lifecycle*: dev, test or prod | `dev` and `test` (pre-production) and `prod` (production) |
| **Infrastructure definition** | *Where exactly*: cluster connector plus namespace | See below |

UD's infrastructure definitions are:

| Environment | Infrastructure | Cluster (connector) | Namespace |
|---|---|---|---|
| `dev` | `pega-ud-dev` | Silver (`apm1081216_k8s_connector`) | `pega-ud-dev` |
| `dev` | `pega-ud-sit` | Silver | `pega-ud-sit` |
| `test` | `pega-ud-uat` | Gold (`apm1081216_gold_k8s_connector`) | `pega-ud-uat` |
| `test` | `pega-ud-perf` | Gold | `pega-ud-perf` |
| `test` | `pega-ud-ai` | Gold | `pega-ud-ai` |
| `prod` | none yet | none yet | none yet |

The Helm release name is the service name, so each app gets its own release in each namespace."

## 3. The flow (show this)

"There's a single stage, **Deploy**, with three steps:

`Promote Image (skipped for UD) → Rolling Deployment → ZAP Scan (UI apps only)`

If anything fails, the stage **rolls back automatically**."

## 4. Step by step (2.5 min)

**Step 1: Promote Image** (runs only when `INFRA_TYPE = nextgen`)
"This step is for teams on the NextGen setup, where each environment has its own image registry (ECR or ACR). It copies the image from the build registry to the target environment's registry. UD's `INFRA_TYPE` is `standard`, so **this step is skipped**. Our clusters pull straight from Quay."

**Step 2: Rollout Deployment** (Kubernetes rolling deploy, 10 min timeout)
"This is the actual deployment:
1. Harness takes the service's Helm chart from our Helm charts repo in Bitbucket (UDINFRA) and fills in the values, including the image tag from CI.
2. It does a **dry run** first, so Kubernetes validates the manifests before anything changes.
3. It then applies the manifests and replaces pods **gradually**. New pods start and must become healthy before old pods are removed, so there's no downtime.
4. It waits until the rollout is complete. If pods don't become healthy within 10 minutes, the step fails.

Pruning is turned off, so a resource removed from the chart isn't deleted from the cluster automatically."

**Step 3: ZAP Security Scan** (runs only when `UIappFlag = true`)
"ZAP is a dynamic security test (DAST). It probes the *running* app over its URL, the way an attacker would. It applies only to apps with a web UI, so it's skipped unless `UIappFlag` is `true`, and it needs `appUrl`.

Note: in template v1 this step is still a **placeholder**. It prints the app name and URL, but no real ZAP scan runs yet."

**Rollback** (automatic)
"The stage's failure strategy is **StageRollback**. If any step fails, Harness runs a Kubernetes rolling rollback and returns the app to the last successful release, with no manual action needed."

## 5. Where to see results (30 sec)

- **Harness run page**: each step's log, including the rendered manifests, the dry-run output and the rollout status.
- **Harness → Services → (app) → Summary**: which image version is running in which environment.
- **The cluster** (for example with kubectl or Lens): the pods and the Helm release in the target namespace.

## 6. Closing summary (30 sec)

| Step | Question it answers |
|---|---|
| Promote Image | Is the image in the target environment's registry? (NextGen only, skipped for UD) |
| Rollout Deployment | Is the new version running and healthy in the namespace? |
| ZAP Scan | Is the running UI safe from common web attacks? (placeholder today) |
| Rollback | If something fails, are we back on the last good version? |

"In short, **CI produces the image and CD runs it**: pick the app, the environment and the namespace, then press Run."

---

## Run Pipeline inputs: what they are and where to get them

**What to say:** "Only 3 choices really matter: *which app*, *which environment* and *which namespace*. The rest is either derived automatically or optional."

### A. Fill these in on every run

| Input | What it is | Where to get it | UD example |
|---|---|---|---|
| **Service** | The app to deploy | Pick it from the list. It must already be created for the app (one-time setup) | `<app-name>` |
| **Service inputs** (artifact/image tag) | Which image version to deploy | The tag produced by the CI run: `release-<branch>-<timestamp>`. Find it in the CI run's Generate_Docker_Tag step, the Git tag in Bitbucket, or Quay | `release-main-12102026143000` |
| **Environment** | Lifecycle stage | `dev` for Silver (dev/SIT), `test` for Gold (UAT/PERF/AI) | `dev` |
| **Infrastructure definition** | Target namespace | Pick one of the definitions under the chosen environment | `pega-ud-sit` |

### B. Optional, or depends on the app

| Input | What it is | When to set it |
|---|---|---|
| `UIappFlag` | Whether to run the ZAP scan | `true` only for apps with a web UI. Default `false` |
| `appUrl` | The app's URL for ZAP | Needed only when `UIappFlag = true` |
| Environment inputs / Service override inputs | Per-environment overrides (for example values or variables that differ in SIT and UAT) | Only if the service or environment defines runtime overrides. Usually left as they are |

**If asked "Why can't I see my app in the Service list?":** "Each app needs a Harness service created once, pointing to its Helm chart and its Quay image. That's part of onboarding the app, and none exist for the Python apps yet."

**If asked "Can I deploy to prod?":** "Not yet. The `prod` environment exists but has no infrastructure definition. Production deployments will also need the ServiceNow change and approval steps."

**If asked "Do I have to pick these every time?":** "No. Save them as an Input Set per app and environment, for example `myapp-sit`. CI can also trigger CD automatically once that's agreed."
