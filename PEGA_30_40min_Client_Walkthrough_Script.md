# GBD Pega Harness Templates — 30–40 Min Word-for-Word Client Walkthrough Script

> **How to use this document during the call**
> - Open this document on your second screen (or side-by-side).
> - **Bold `[SHOW ON SCREEN]`** = what to click or scroll to on your shared screen.
> - **Quoted text (`> "..."`)** = read this out loud word-for-word at a calm, normal speaking pace.
> - **`[PAUSE]`** = take a 3-second breath or invite questions so the call stays interactive and hits 30–40 minutes naturally.

---

## BEFORE THE CALL — 1-Minute Setup

Open these **2 browser tabs** in Harness Code before you start screen sharing:

1. **Tab 1 (CI Template):** `ci/GBD_PEGA_Export_Build_Pipeline_Template.yaml`
   https://app.harness.io/ng/account/pC_7h33wQTeZ_j-libvF4A/module/code/orgs/BambooEnablement/projects/APM1082719/repos/harness-review/files/feature/pega/~/ci/GBD_PEGA_Export_Build_Pipeline_Template.yaml
2. **Tab 2 (CD Template):** `cd/GBD_PEGA_Deploy_Import_Pipeline_Template.yaml`
   https://app.harness.io/ng/account/pC_7h33wQTeZ_j-libvF4A/module/code/orgs/BambooEnablement/projects/APM1082719/repos/harness-review/files/feature/pega/~/cd/GBD_PEGA_Deploy_Import_Pipeline_Template.yaml

*(Keep Tab 1 scrolled to Line 1 when you start sharing.)*

---

## PART 1: Welcome & Big Picture (00:00 – 03:00 | ~3 mins)

**[SHOW ON SCREEN]:** Stay on **Tab 1 (`ci/GBD_PEGA_Export_Build_Pipeline_Template.yaml`)**, Lines 1–10.

**[READ OUT LOUD]:**
> "Hi everyone, thanks for joining today. In this session, I'll walk you through the two golden Harness pipeline templates we created for GBD Pega applications — one for **Export and Build (CI)**, and one for **Deploy and Import (CD)**."
>
> "Before we dive into the YAML line by line, here is the big picture of how this replaces our legacy Bamboo setup. Across GBD Pega, we reviewed **127 existing Bamboo plans** — **45 build/export plans** and **82 import/deploy plans** — plus XL Release handoffs."
>
> "Instead of migrating those into 127 separate Harness pipelines that everyone has to maintain individually, we built **just two reusable golden templates**:
> - First, **`GBD_PEGA_Export_Build_Pipeline`** handles all 45 Bamboo build and export plans. It exports the Pega product rule — or zips custom Pega Java code — runs optional verification checks, and uploads the `.zip` package to JFrog Artifactory.
> - Second, **`GBD_PEGA_Deploy_Import_Pipeline`** handles all 82 Bamboo import plans and replaces XL Release. It pulls the `.zip` from Artifactory, runs approvals, imports into the target Pega environment — from DEV all the way to PROD — runs post-import checks, and automatically rolls back if anything fails."
>
> "The key design principle is that **teams never edit or clone these templates**. Every optional Bamboo task is controlled by a simple `true` or `false` switch. Each application and environment just creates a Harness **Input Set** to turn on the switches it needs."
>
> "I'll walk through the CI template first for about 12 minutes, pause for any CI questions, then walk through the CD template for about 15 minutes, and wrap up with how onboarding works and open Q&A."

**[PAUSE — glance to make sure everyone can see your screen clearly.]**

---

## PART 2: CI Template Walkthrough — Export & Build (03:00 – 15:00 | ~12 mins)

**File:** `ci/GBD_PEGA_Export_Build_Pipeline_Template.yaml` (Tab 1)

---

### Step 2.1 — Stage Design & Kubernetes Build Infrastructure (03:00 – 04:30)

**[SHOW ON SCREEN]:** Scroll to **Lines 23–47**. Point your cursor at `type: CI`, `sharedPaths`, and `infrastructure: type: KubernetesDirect`.

**[READ OUT LOUD]:**
> "Let's start with the CI template. Looking at lines 23 to 47, you'll notice the entire export and build runs inside **one single CI stage** called `Pega_Export_Build`."
>
> "Why one stage? In Bamboo, these plans run as a single job on one workspace. Keeping everything in one Harness CI stage means every step runs on the **same Kubernetes pod** and shares the same working folder — `/shared/pega_export` on line 37. So the exported Pega `.zip` stays right on disk without having to pass artifacts across stages."
>
> "For infrastructure, on line 44, we use **`KubernetesDirect`** pointing to your APM's Kubernetes connector and namespace. We use KubernetesDirect instead of Harness Cloud because Pega and internal Artifactory sit on Elevance's private network."
>
> "Also, all steps run using a single pinned **`buildImage`** that already has Java, Maven, `prpcServiceUtils`, `zip`, `curl`, and JFrog CLI pre-installed. That eliminates all the old Bamboo agent capability setup, Vault token scripts, and `pip install` tasks."

---

### Step 2.2 — Cloning the Application & Helper Repositories (04:30 – 05:30)

**[SHOW ON SCREEN]:** Scroll to **Lines 54–84**. Point at `Clone_Application_Repo` (line 55) and `Clone_Build_Helper_Repo` (line 70) with `when: condition: <+pipeline.variables.cloneHelperRepo> == "true"` (line 76).

**[READ OUT LOUD]:**
> "Next, lines 54 to 84 handle source checkout using Harness's native `GitClone` steps. You might notice `cloneCodebase` is set to `false` up on line 35 — that's intentional so we can cleanly clone **two** separate repositories into two separate folders."
>
> "Step 1, **`Clone_Application_Repo`**, always runs. It clones your application's Pega rules repository — or your custom Java repository if you're running a JVM package build."
>
> "Step 2, **`Clone_Build_Helper_Repo`**, is controlled by the `cloneHelperRepo` switch on line 76. Many Bamboo plans checked out a shared helper repo like `gbd_pega_build` or `DevopsUtilities`. If your app needs it, you leave `cloneHelperRepo` set to `true`; if not, set it to `false` and Harness skips it cleanly."

---

### Step 2.3 — `Pega_Prepare`: All Pre-Export Tasks Grouped Together (05:30 – 08:00)

**[SHOW ON SCREEN]:** Scroll to **Lines 97–105**, then slowly scroll down through the script blocks at **Lines 145–233**:
- Line 146: `VALIDATE_PRODUCT_LIST`
- Line 155: `HANDLE_RULESET_VERSIONS`
- Line 174: `RESOLVE_INS_KEYS`
- Line 186: `BUILD_MODE = RULE_EXPORT` (`prpcServiceUtils.properties`)
- Line 211: `PREPARE_EXPORT_FOLDER`
- Line 218: `DOWNLOAD_PREVIOUS_BUILD`

**[READ OUT LOUD]:**
> "Now let's look at Step 3, **`Pega_Prepare`**, starting on line 97. In Harness CI, every `Run` step spins up its own container inside the pod. So instead of creating 6 separate steps for 6 small Bamboo prep tasks, we grouped all pre-export tasks into one fast container. Each legacy Bamboo task is simply an `if` block controlled by its own switch."
>
> "Let me walk through the six blocks inside `Pega_Prepare`:
> 1. **Line 146 — Product List Validation (`validateProductList`):** Reads a CSV from your repo listing `<productName>,<version>` per line and strips out comments and blank lines.
> 2. **Line 155 — Ruleset Version Locking (`handleRulesetVersions`):** For teams that lock or unlock Pega ruleset versions before export, this sends an XML request to Pega's locking REST service (`LOCK` or `UNLOCK`), checks for `Success`, and captures the `<ProductInsKey>` from the response.
> 3. **Line 174 — Product INS Keys (`resolveInsKeys`):** If your app exports multiple product INS keys, you can pass them either as a comma-separated input or from a file in your repo, and it saves them to `ins_keys.txt` for the export step.
> 4. **Line 186 — `prpcServiceUtils.properties` (`propertiesSource`):** This only runs in `RULE_EXPORT` mode. You have two options: **`GENERATE`** (the default, used by 31 of 45 plans) builds the properties file automatically from your pipeline inputs; or **`REPO`** copies the properties file you already keep in Git. Either way — look at lines 191 to 198 — the Pega password **never lives in Git**. Harness injects it at runtime from Vault via Harness Secrets, and line 207 makes sure the password line is never printed to the build log.
> 5. **Line 211 — Export & Staging Folders (`prepareExportFolder`):** Creates the export and staging folders and sets permissions (`chmod 775`), replacing Bamboo's folder permission tasks.
> 6. **Line 218 — Previous Build Baseline (`downloadPreviousBuild`):** Optionally downloads the latest `.zip` from Artifactory into a `previous/` folder if your team compares against the last build. Notice on line 221 it passes the Artifactory token via `JF_ACCESS_TOKEN` and unsets it immediately on line 232 so it's never exposed on the command line."

---

### Step 2.4 — `Pega_Build_Package`: Rule Export AND Custom Java in One Step (08:00 – 10:00)

**[SHOW ON SCREEN]:** Scroll to **Lines 241–333**. Point at:
- Line 245: `timeout: 3h`
- Line 277: `if [ "$BUILD_MODE" = "RULE_EXPORT" ]`
- Line 284: `prpcServiceUtils.sh export`
- Line 299: `RUN_PACKAGE_BUILD` (Maven `pom.xml`)
- Line 315: `COLLECT_PRODUCT_FILE`
- Line 321: `else` (`JVM_PACKAGE`)

**[READ OUT LOUD]:**
> "Step 4, **`Pega_Build_Package`**, starting at line 241, is the core build step with a 3-hour timeout to handle large Pega exports."
>
> "Notice how one template covers **both** types of Bamboo build plans using the `buildMode` switch:
> - **First, `RULE_EXPORT` mode (lines 277 to 320)** — this covers 40 of the 45 Bamboo plans. It runs `prpcServiceUtils.sh export` on line 284. If `resolveInsKeys` is turned on, it loops through every INS key in `ins_keys.txt` and exports each one. Otherwise, it exports by `productRuleName` and `productRuleVersion`.
> - Right below that, on **line 299**, if your team uses a helper Maven `pom.xml` to package the exported rules, turning on `runPegaPackageBuild` runs `mvn clean install`.
> - Then on **line 315**, `collectProductFile` collects the exported `.zip` files from both the Pega export folder and the Maven output folder into one unified `artifactStagingDir`.
> - **Second, `JVM_PACKAGE` mode (lines 321 to 333)** — this covers the 5 custom-Java / GAP plans. It skips Pega completely, zips your `sourceFolderToZip` into `PEGAJVM_<timestamp>.zip`, generates a SHA-256 checksum file, and copies the zip into the exact same `artifactStagingDir`."

---

### Step 2.5 — `Pega_Verify`: Check-In, Guardrail Score, and PegaUnit (10:00 – 11:30)

**[SHOW ON SCREEN]:** Scroll to **Lines 342–418**. Point at:
- Line 377: `CHECKIN`
- Line 390: `RUN_GUARDRAIL` and `FAIL_ON_METRICS` (line 397)
- Line 404: `RUN_PEGA_UNIT`
- Lines 414–418: `reports: type: JUnit`

**[READ OUT LOUD]:**
> "Step 5, **`Pega_Verify`**, handles three optional post-build checks — all off by default so teams opt in only to what they need:
> 1. **Line 377 — Source Code Check-In (`checkinExportedRules`):** Commits and pushes the exported rules back to Git so the repository always matches the product file that was built.
> 2. **Line 390 — Pega Guardrail Score (`runGuardrailMetrics`):** Calls Pega's Guardrail REST API and compares the score against your target (default `60`). One thing teams always ask: will this suddenly start failing builds? No — Bamboo never failed builds on guardrail score, so `failOnMetrics` defaults to `false`. It stays advisory unless your team deliberately sets `failOnMetrics=true` to enforce a gate.
> 3. **Line 404 — PegaUnit Tests (`runPegaUnit`):** Calls Pega's unit test REST API asking for JUnit XML. Look at lines 414 to 418 — Harness reads that XML natively and displays pass/fail results right on the **Tests tab** of the pipeline execution."

---

### Step 2.6 — `Publish_Artifact`, `Notify` Stage, and CI Variables (11:30 – 14:00)

**[SHOW ON SCREEN]:** Scroll to **Lines 422–434** (`Publish_Artifact`), then **Lines 445–481** (`Notify`), then briefly scroll to **Lines 487–515** (`variables: GROUP 0`).

**[READ OUT LOUD]:**
> "Step 6, **`Publish_Artifact`** on line 422, is a native Harness **`ArtifactoryUpload`** step. Because both `RULE_EXPORT` and `JVM_PACKAGE` stage their `.zip` in the same staging folder, this single native step replaces all of Bamboo's custom JFrog CLI scripts, spec files, and checksum helpers. If a team leaves files on a shared folder instead of Artifactory, they can set `publishArtifact=false`."
>
> "Right below that, on **line 445**, is Stage 2: **`Notify`**. This is a lightweight `Custom` stage that sends a native email with the app name, build mode, product version, Artifactory path, and clickable execution link when `sendNotification=true`. We put it in a `Custom` stage because Harness CI stages don't have a native Email step — and notice its failure strategy on line 456 is set to **`Ignore`**, so an email hiccup will never fail a successful build."
>
> "Finally, if we scroll down to **line 487**, all the pipeline variables are neatly grouped in execution order. Most optional switches default to `false` or `NA`, so when a team onboards an app, they only fill in their Input Set with their repo, Pega URL, Artifactory path, Vault secret IDs, and flip on the few switches their app uses."

---

### CI Check-In Pause (14:00 – 15:00)

**[READ OUT LOUD]:**
> "That covers the entire CI Export & Build template. Before I switch over to the CD Deploy & Import template, are there any questions or doubts on the CI side?"

**[PAUSE — answer any CI questions using the Q&A Cheat Sheet at the end of this script if needed.]**

---

## PART 3: CD Template Walkthrough — Deploy & Import (15:00 – 30:00 | ~15 mins)

**[SHOW ON SCREEN]:** Switch to **Tab 2 (`cd/GBD_PEGA_Deploy_Import_Pipeline_Template.yaml`)**, scrolled to Line 1.

---

### Step 3.1 — Stage 1: Approval Gate (15:00 – 16:30)

**[SHOW ON SCREEN]:** Scroll to **Lines 17–46**. Point at `when: condition: <+pipeline.variables.requireApproval> == "true"` (line 30) and `type: HarnessApproval` (line 37).

**[READ OUT LOUD]:**
> "Now let's walk through the CD template — **`GBD_PEGA_Deploy_Import_Pipeline`** — which replaces 82 Bamboo import plans and XL Release."
>
> "Stage 1, on lines 17 to 46, is an optional **`Approval`** stage using Harness's native `HarnessApproval` step with a 1-day timeout. This replaces Bamboo's Release Management gate and XL Release approvals."
>
> "Notice we put the approval **before** anything is downloaded or touched on the target environment. For `DEV`, you simply set `requireApproval=false` in the DEV Input Set; for `SIT`, `UAT`, and `PROD`, you keep it `true` and pass in your environment's approver user group."

---

### Step 3.2 — Stage 2: Why a CD `Deployment` Stage + `CustomDeployment` on Delegate (16:30 – 18:30)

**[SHOW ON SCREEN]:** Scroll to **Lines 63–102**. Point at:
- Line 66: `type: Deployment`
- Line 75: `action: type: StageRollback`
- Line 77: `deploymentType: CustomDeployment`
- Lines 81–89: `service` and `environment` / `infrastructureDefinitions`
- Lines 97–102: `Fetch_Instances`

**[READ OUT LOUD]:**
> "Stage 2, **`Pega_Deploy`**, is the heart of this template, and I want to highlight **why** we modeled it as a Harness CD `Deployment` stage with a **Custom Deployment Template** instead of just running shell scripts in a CI stage."
>
> "Pega is a third-party platform, so Harness doesn't have a built-in Pega deploy type like Kubernetes. Using a **Custom Deployment Template** gives us four big benefits:
> 1. **Real Services and Environments (lines 81–89):** The exact same template serves `DEV`, `SIT`, `UAT`, `PERF`, and `PROD` cleanly through Harness Environments.
> 2. **Live Dashboard Tracking:** Step 1 on line 97, **`Fetch_Instances`**, registers the Pega nodes as deployment instances, so every deployment shows up on Harness's Services and Environments dashboards for audit and visibility.
> 3. **Automatic Rollback (line 75):** Because this is a Deployment stage, its failure strategy is **`StageRollback`**. If any step fails, Harness automatically executes the rollback steps — no manual scrambling.
> 4. **Delegate Execution:** Every step runs directly on the **Harness Delegate** (`onDelegate: true`) — which is where `prpcServiceUtils` and the Pega archive folder actually live, matching Bamboo's host model without spinning up pods or copying files across stages."

---

### Step 3.3 — `Fetch_And_Prepare`: Everything Before Import (18:30 – 22:00)

**[SHOW ON SCREEN]:** Scroll to **Lines 115–264**. Slowly walk down through each block:
- Line 135: `CLONE_CONFIG_REPO`
- Lines 145–162: Artifactory download (`LATEST` vs `EXACT`, `ARTIFACT` & `PREVIOUS`)
- Line 165: `STAGED` (copy to `ARCHIVE_PATH` + `chmod`)
- Line 173: `RESOLVE_INS_KEYS`
- Lines 195–233: `prpcServiceUtils.properties` (`REPO` vs `GENERATE`, `chmod 600`)
- Lines 236–250: `CREATE_RESTORE_POINT` (`manageRestorePoints` → `restore_point.txt`)
- Lines 253–259: `RUN_DB_VALIDATION` (Oracle `RULE,DATA`)

**[READ OUT LOUD]:**
> "Step 2, **`Fetch_And_Prepare`** (starting on line 115), runs on the Delegate and handles all pre-import tasks in one clean script:
> 1. **Line 135 — Config Repository (`cloneConfigRepo`):** If your team keeps deployment scripts, property files, or INS keys in a Git config repo, this clones it onto the delegate using a temporary git credential helper (so the Git token is never exposed on the command line) and unsets the helper immediately after.
> 2. **Line 145 — Artifactory Package Download (Core — always runs):** Downloads the `.zip` from Artifactory using `JF_ACCESS_TOKEN`. You choose between two modes:
>    - **`LATEST` (default):** Automatically searches Artifactory for the newest matching `.zip` **and** saves the second-newest filename into `PEGA_PREVIOUS_PACKAGE` (line 156) in case we ever need to roll back by re-importing the previous version.
>    - **`EXACT`:** Downloads the exact filename you pass in `artifactName`.
> 3. **Line 165 — Staging to Pega Archive Folder (`stageProductFile`):** Copies the downloaded `.zip` into the folder the Pega node reads (like `/apps/DevOps/Products`) and applies `chmod` if configured.
> 4. **Line 173 — Product INS Keys (`resolveInsKeys`):** Reads INS keys from input or your config repo file if your import runs per INS key.
> 5. **Line 195 — `prpcServiceUtils.properties` (Core):** Just like CI, supports both **`REPO`** mode (copies your repo's properties file and refreshes only `import.archive.path` and `pega.rest.password` from Vault) and **`GENERATE`** mode (builds the full properties file with all Pega import flags like `import.mode`, `commitRate`, `compileLibraries`, `preserveOrder`, `bypassSchema`). Look at line 231: it sets `chmod 600` and never prints the file to logs.
> 6. **Line 236 — Create Pega Restore Point (`createRestorePoint`, default `true`):** Before touching Pega, this calls `prpcServiceUtils.sh manageRestorePoints` to create a restore point and saves its name into `restore_point.txt` on the delegate so rollback can use it automatically if anything goes wrong.
> 7. **Line 253 — Oracle DB Validation (`runDbValidation`):** For teams that run Oracle ORA error checks on `RULE` and `DATA` schemas before import, this runs your validation script across each configured schema."

---

### Step 3.4 — `Pega_Import`: Core Import Step (22:00 – 23:00)

**[SHOW ON SCREEN]:** Scroll to **Lines 423–453**. Point at `if [ "$USE_INS_KEYS" = "true" ]` (line 441) and `prpcServiceUtils.sh import` (lines 447 & 451).

**[READ OUT LOUD]:**
> "Step 3, **`Pega_Import`** (lines 423 to 453), is the core step across all 82 Bamboo import plans, with a 2-hour timeout."
>
> "It handles all three import patterns seamlessly:
> - If `resolveInsKeys=true`, it loops through each product INS key in order and runs `prpcServiceUtils.sh import` for each one.
> - If `importAllInDirectory=true`, `import.archive.path` was set to the folder path in Step 2 so Pega imports all product files in that directory.
> - Otherwise, it runs a standard single-archive import."

---

### Step 3.5 — `Post_Import` & `Cleanup_Import_Folder` (23:00 – 25:30)

**[SHOW ON SCREEN]:** Scroll to **Lines 487–546** (`Post_Import`), then **Lines 620–640** (`Cleanup_Import_Folder`).

**[READ OUT LOUD]:**
> "After the import finishes, Step 4 — **`Post_Import`** (lines 487 to 546) — runs whichever post-deployment checks your team enables:
> - **Line 503 (`updatePostDeployInsKey`):** Runs your post-deploy INS key activity script.
> - **Line 508 (`runPostDeployCheck`):** Runs your custom post-deployment verification script.
> - **Line 514 (`runRegressionTests`):** Runs your automated QA regression suite.
> - **Line 520 (`verifyAfterImport`, default `true`):** A built-in Harness health check that calls Pega's `/api/v1/applications/<app>` endpoint and verifies an **HTTP 200** response.
> - **Line 531 (`runPegaUnit`):** Runs a PegaUnit test suite on the target environment and saves the JUnit XML report.
> - **Line 541 (`publishTestReports`, default `true`):** Uploads all generated JUnit XML reports to Artifactory right next to the deployed package. Quick note here: Harness's native Tests tab only exists on CI stages, so in CD we summarize results in the log and archive the XML in Artifactory as release evidence."
>
> "Then Step 5, **`Cleanup_Import_Folder`** (lines 620 to 640), runs on **`stageStatus: All`** — meaning both on success and on failure — to delete the temporary `.zip`, `prpcServiceUtils.properties`, and `search.json` from the delegate. Notice line 636: it **deliberately keeps `restore_point.txt`** on disk so rollback always has it."

---

### Step 3.6 — Automatic Rollback (`Rollback_To_Restore_Point`) (25:30 – 27:30)

**[SHOW ON SCREEN]:** Scroll to **Lines 655–709**. Point at:
- Line 667: `condition: <+pipeline.variables.enableRollback> == "true"`
- Lines 690–695: `RESTORE_POINT` branch (`prpcServiceUtils.sh rollback`)
- Lines 696–709: `REIMPORT` branch (downloads previous package from Artifactory and re-imports it)

**[READ OUT LOUD]:**
> "Now let's look at one of the biggest improvements over Bamboo: **automatic rollback**, on lines 655 to 709."
>
> "Whenever any step inside `Pega_Deploy` fails and `enableRollback=true` (the default), Harness automatically triggers **`Rollback_To_Restore_Point`**. It supports two modes:
> 1. **`RESTORE_POINT` (default, lines 690–695):** Reads the restore point name saved in `restore_point.txt` and runs `prpcServiceUtils.sh rollback` to revert Pega cleanly back to its pre-import state.
> 2. **`REIMPORT` (lines 696–709):** If a team prefers re-importing the previous version — or if no restore point was created — it automatically falls back to downloading the previous Artifactory package (which `Fetch_And_Prepare` already identified, or one you override via `previousArtifactName`) and runs `prpcServiceUtils.sh import` to restore the prior release."

---

### Step 3.7 — Stage 3: `Notify` & Environment Input Sets (27:30 – 30:00)

**[SHOW ON SCREEN]:** Scroll to **Lines 759–786** (`Notify`), then scroll briefly to **Lines 933–936** (`targetEnvironment`).

**[READ OUT LOUD]:**
> "Finally, Stage 3 — **`Notify`** (lines 759 to 786) — runs on both success and failure when `sendNotification=true`. It emails release notes containing the APM ID, Pega application and version, target environment, exact imported package name, deployment status, and the Harness execution link. Just like CI, its failure strategy is `Ignore` so an email issue never marks a successful deployment as failed."
>
> "And down in the variables section — for example line 933 — `targetEnvironment` supports `DEV`, `SBX`, `CI`, `SIT`, `CRT`, `UAT`, `PERF`, and `PROD`. Each environment gets its own Input Set with its own Pega URL, Vault secret ID, approval toggle, and rollback preference."

---

## PART 4: How Teams Onboard an App (30:00 – 34:00 | ~4 mins)

**[SHOW ON SCREEN]:** Stay on **Tab 2** or show **Lines 793–849** (Group 0 + Stage 1/2 wiring).

**[READ OUT LOUD]:**
> "So what does it actually take to onboard a Pega application to these two templates? It's very straightforward — **zero template code changes**."
>
> "For each Pega application, we just create:
> 1. **One CI Input Set** pointing to the app's Bitbucket repo, DEV Pega URL + Vault secret ID, Artifactory target path, `buildMode` (`RULE_EXPORT` or `JVM_PACKAGE`), and whichever optional switches the app used in Bamboo.
> 2. **One CD Input Set per target environment** (`DEV`, `SIT`, `UAT`, `PROD`) pointing to the Harness Service/Environment/Infrastructure, Artifactory source path, target Pega URL + Vault secret ID, `requireApproval` (`false` for DEV, `true` above), and any custom scripts from your config repo."
>
> "Once those Input Sets are in place, you get standardized builds, Vault-managed secrets, dashboard visibility across all environments, and automatic rollback out of the box."
>
> "That completes the walkthrough of both templates. I'd love to open it up now for any questions or doubts you have."

---

## PART 5: Open Q&A — Ready-to-Read Answers for Client Doubts (34:00 – 40:00 | ~6 mins)

*(If the client asks any of these, jump to the listed line number and read the quoted answer out loud.)*

### 1. "Why only 2 templates instead of separate pipelines for each app?"
- **[SHOW]:** CI Lines 487–515 / CD Lines 793–820
- **[READ]:** *"All 45 Bamboo build plans and 82 import plans follow the same core flow and only differ by optional tasks. Putting those optional tasks behind `true/false` switches means we maintain 2 golden templates instead of 127 pipelines, while each app customizes behavior through its Input Set."*

### 2. "Why does CI run in Kubernetes while CD runs on the Delegate?"
- **[SHOW]:** CI Lines 38–47 / CD Lines 48–60
- **[READ]:** *"CI is a stateless build that runs cleanly inside a pinned Kubernetes container image. CD runs on the Delegate inside a Custom Deployment stage because `prpcServiceUtils` and the Pega archive folder live on the delegate host — matching Bamboo's model while giving us Harness Services/Environments dashboards and automatic rollback."*

### 3. "We already have our own `prpcServiceUtils.properties` in Git. Do we have to stop using it?"
- **[SHOW]:** CI Lines 188–193 / CD Lines 196–205
- **[READ]:** *"Not at all. Just set `propertiesSource=REPO` and point `repoPropertiesFile` to your file. Harness copies your file, updates only the archive path and injects the Pega password from Vault at runtime, leaving all your other settings untouched."*

### 4. "What about our custom Bamboo scripts (Oracle ORA check, post-deploy check, regression tests)?"
- **[SHOW]:** CD Lines 253–259, 503–518
- **[READ]:** *"They are all supported. Keep those scripts in your config repo, turn on the matching switch — `runDbValidation`, `updatePostDeployInsKey`, `runPostDeployCheck`, or `runRegressionTests` — and point the script variable to your file path."*

### 5. "What if our app exports or imports multiple Product INS keys, or multiple `.zip` files?"
- **[SHOW]:** CI Lines 286–291 / CD Lines 189–194, 441–449
- **[READ]:** *"Both are built in. Turn on `resolveInsKeys=true` to loop through every INS key in order, and in CD you can turn on `importAllInDirectory=true` to import every `.zip` archive in the folder."*

### 6. "How are our 5 custom-Java / JVM Pega apps handled?"
- **[SHOW]:** CI Lines 321–333, 491–496
- **[READ]:** *"Just set `buildMode=JVM_PACKAGE` in the CI Input Set. The template skips Pega completely, zips the Java folder with a timestamp and SHA-256 checksum, and uploads it to Artifactory using the same native step."*

### 7. "Are Pega, Artifactory, or Git passwords safe? Are they ever in Git or logs?"
- **[SHOW]:** CI Lines 191–207 / CD Lines 137–141, 231–233, 637
- **[READ]:** *"No credentials ever live in Git or the template. All passwords and tokens come from Vault-backed Harness Secrets at runtime. Generated property files are set to `chmod 600`, password lines are never printed, Git uses a temporary credential helper that is unset right after cloning, and CD cleanup deletes the properties file after the run."*

### 8. "What happens if an import fails halfway through?"
- **[SHOW]:** CD Lines 70–75, 655–709
- **[READ]:** *"Because `Pega_Deploy` has `StageRollback`, Harness automatically triggers `Rollback_To_Restore_Point` when `enableRollback=true`. By default it rolls Pega back to the Restore Point created before import, or it can automatically re-import the previous Artifactory package."*

### 9. "Won't the Cleanup step delete the restore point info before rollback runs?"
- **[SHOW]:** CD Lines 636–640, 678–682
- **[READ]:** *"No — Cleanup removes the `.zip` and properties file, but explicitly leaves `restore_point.txt` on the delegate so the rollback step can read it."*

### 10. "What happened to XL Release?"
- **[SHOW]:** CI Lines 441–443 / CD Lines 17–46, 759–786
- **[READ]:** *"XL Release is replaced by this CD template. Approvals, environment targeting, import, post-deploy checks, automatic rollback, and release-note emails are all handled directly inside Harness."*

### 11. "Why does PegaUnit appear on the Harness Tests tab in CI, but not in CD?"
- **[SHOW]:** CI Lines 414–418 / CD Lines 482–486, 541–546
- **[READ]:** *"Harness only supports the native Tests tab on CI stages. So CI renders PegaUnit right on the Tests tab, while CD prints the summary in the log and uploads the JUnit XML files to Artifactory next to the deployed package as audit/release evidence."*

### 12. "Will a low Guardrail score fail our CI build?"
- **[SHOW]:** CI Lines 388–400, 764–768
- **[READ]:** *"Not by default. `failOnMetrics` defaults to `false` so it stays advisory just like Bamboo. A team can flip it to `true` whenever they want to enforce a minimum score."*

### 13. "Can we deploy an exact older `.zip` file instead of the latest one?"
- **[SHOW]:** CD Lines 149–160, 897–909
- **[READ]:** *"Yes. Set `artifactSelection=EXACT` and put the filename in `artifactName`. By default it's `LATEST`, which pulls the newest matching `.zip` automatically."*

### 14. "Can we turn off approvals or rollback in DEV so testing is faster?"
- **[SHOW]:** CD Lines 817–820, 1127–1130
- **[READ]:** *"Yes — in your DEV Input Set, just set `requireApproval=false` and `enableRollback=false`, while keeping both `true` for SIT, UAT, and PROD."*

### 15. "What if a Pega export or import takes a long time — will Harness time out?"
- **[SHOW]:** CI Line 245 / CD Lines 119, 427, 491
- **[READ]:** *"We sized the timeouts for real Pega workloads: CI `Pega_Build_Package` has a 3-hour timeout, CD `Fetch_And_Prepare` has 1h 30m, `Pega_Import` has 2 hours, and `Post_Import` has 3 hours — plus configurable `prpcServiceUtils` request timeouts."*

---

## Closing Line (40:00)

**[READ OUT LOUD]:**
> "Thanks everyone for the great questions. If you'd like, we can pick one pilot Pega application next and map its Bamboo tasks into a CI and CD Input Set together. Let me know which app you'd like to start with."
