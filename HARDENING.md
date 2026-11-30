<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-atmos-terraform-plan/v5.7.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-atmos-terraform-plan/v5.7.1** was hardened automatically. 55 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps that reference actions by mutable tag instead of a 40-char commit SHA: actions/checkout@v4 (line 98), cloudposse/github-action-setup-atmos@v2 (line 109), cloudposse/github-action-atmos-get-setting@v2 (line 117), aws-actions/configure-aws-credentials@v4 (lines 257, 459), actions/cache@v4 (line 318), cloudposse/github-action-terraform-plan-storage@v1 (lines 476, 495), infracost/actions/setup@v3 (line 514), actions/upload-artifact@v4 (line 627).

Locations:

- `action.yml:98`
- `action.yml:109`
- `action.yml:117`
- `action.yml:257`
- `action.yml:318`
- `action.yml:459`
- `action.yml:476`
- `action.yml:495`
- `action.yml:514`
- `action.yml:627`

### github-env-injection (severity: high)

Step 'Set atmos cli config path vars' writes a value built from inputs.atmos-config-path to $GITHUB_ENV with no sanitization: echo "ATMOS_CLI_CONFIG_PATH=$(realpath ${{ inputs.atmos-config-path }})" >> $GITHUB_ENV

Locations:

- `action.yml:105`

### github-env-injection (severity: high)

Step 'Set atmos cli base path vars' writes ATMOS_BASE_PATH to $GITHUB_ENV with no printf|tr -d '\n\r' sanitization. The value comes from steps.atmos-settings.outputs.settings (base-path): echo "ATMOS_BASE_PATH=$(realpath ${ATMOS_BASE_PATH:-./})" >> $GITHUB_ENV

Locations:

- `action.yml:274`

### github-env-injection (severity: high)

Step 'Define Job Variables' writes values derived from inputs.stack, inputs.component, inputs.sha and steps.atmos-settings outputs (STACK_NAME, COMPONENT_NAME, COMPONENT_SLUG, PLAN_FILE, etc.) to $GITHUB_OUTPUT with no newline sanitization, e.g. echo "stack_name=${STACK_NAME}" >> $GITHUB_OUTPUT

Locations:

- `action.yml:303`

### github-env-injection (severity: high)

Step 'Set Plan Results' writes step outputs straight to $GITHUB_OUTPUT with no sanitization: echo "plan_file=${{ steps.vars.outputs.plan_file }}" >> $GITHUB_OUTPUT (the plan_file_json write has the same problem).

Locations:

- `action.yml:523`

### script-injection (severity: high)

Rule (a): step 'Set atmos cli config path vars' puts an expression directly in run: echo "ATMOS_CLI_CONFIG_PATH=$(realpath ${{ inputs.atmos-config-path }})" >> $GITHUB_ENV

Locations:

- `action.yml:105`

### script-injection (severity: high)

Rule (a): step 'Add Terraform and OpenTofu to Aqua' puts expressions directly in run:, e.g. if [[ "${{ fromJson(steps.atmos-settings.outputs.settings).terraform-version }}" != "" ...; VERSION="${{ fromJson(steps.atmos-settings.outputs.settings).opentofu-version }}"; if [[ "${{ inputs.debug }}" == "true" ]]

Locations:

- `action.yml:217`

### script-injection (severity: high)

Rules (a) and (b): step 'Set atmos cli base path vars' has ATMOS_BASE_PATH="${{ fromJson(steps.atmos-settings.outputs.settings).base-path }}" and then expands it unquoted in realpath ${ATMOS_BASE_PATH:-./}.

Locations:

- `action.yml:273`

### script-injection (severity: high)

Rule (a): step 'Define Job Variables' puts expressions directly in run:, e.g. STACK_NAME=$(echo "${{ inputs.stack }}" | sed 's#/#_#g'); COMPONENT_PATH=${{ fromJson(steps.atmos-settings.outputs.settings).component-path }}; PLAN_FILE="$( realpath ${COMPONENT_PATH})/$COMPONENT_SLUG-${{ inputs.sha }}.planfile". Rule (b) also applies: ${COMPONENT_PATH} is expanded unquoted.

Locations:

- `action.yml:287`

### script-injection (severity: high)

Rule (a): step 'Atmos Terraform Plan' puts many expressions directly in run:, e.g. rm -f ./${{ steps.vars.outputs.component_path }}/.terraform/environment; base_cmd+=" --identity=${{ inputs.identity }}"; atmos terraform plan ${{ inputs.component }} --stack ${{ inputs.stack }}; -repo "${{ github.event.repository.name }}"; ${{ fromJson(steps.atmos-settings.outputs.settings).command }} show -json ...

Locations:

- `action.yml:343`

### script-injection (severity: high)

Rule (a): step 'Set Plan Results' puts expressions directly in run:: if [[ -f "${{ steps.vars.outputs.plan_file }}" ]]; echo "plan_file=${{ steps.vars.outputs.plan_file }}" >> $GITHUB_OUTPUT

Locations:

- `action.yml:522`

### script-injection (severity: high)

Rule (a): step 'Generate Infracost Diff' puts expressions directly in run:: --path="${{ steps.vars.outputs.plan_file }}.json" --project-name "${{ inputs.stack }}-${{ inputs.component }}"

Locations:

- `action.yml:541`

### script-injection (severity: high)

Rule (a): step 'Debug Infracost' puts an expression directly in run:: cat ${{ steps.vars.outputs.plan_file }}.json

Locations:

- `action.yml:557`

### script-injection (severity: high)

Rule (a): step 'Set Infracost Variables' puts an expression directly in run:: sed -i "s/%INFRACOST_SUMMARY%/${INFRA_COST_SUMMARY}/" ${{ steps.vars.outputs.step_summary_file }}

Locations:

- `action.yml:577`

### script-injection (severity: high)

Rule (a): step 'Store Component Metadata to Artifacts' puts expressions directly in run:: echo -n '{ "stack": "${{ inputs.stack }}", "component": "${{ inputs.component }}", ... }' > "metadata/${{ steps.vars.outputs.component_slug }}.metadata.json"

Locations:

- `action.yml:584`

### script-injection (severity: high)

Rules (a) and (b): step 'Publish Summary or Generate GitHub Issue Description for Drift Detection' puts expressions directly in run: (if [[ "${{ inputs.drift-detection-mode-enabled }}" == "true" ]]; STEP_SUMMARY_FILE="${{ steps.vars.outputs.issue_file }}") and expands ${STEP_SUMMARY_FILE} unquoted (rm -f ${STEP_SUMMARY_FILE}; if [ -f ${STEP_SUMMARY_FILE} ]).

Locations:

- `action.yml:592`

### script-injection (severity: high)

Rule (a): step 'Exit status' puts an expression directly in run:: exit ${{ steps.atmos-plan.outputs.result }}

Locations:

- `action.yml:639`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.atmos-config-path }}" appears directly in run: block of step "Set atmos cli config path vars"; move to env: map

Locations:

- `action.yml:105`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.debug }}" appears directly in run: block of step "Add Terraform and OpenTofu to Aqua"; move to env: map

Locations:

- `action.yml:235`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Define Job Variables"; move to env: map

Locations:

- `action.yml:287`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Define Job Variables"; move to env: map

Locations:

- `action.yml:290`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.sha }}" appears directly in run: block of step "Define Job Variables"; move to env: map

Locations:

- `action.yml:293`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.sha }}" appears directly in run: block of step "Define Job Variables"; move to env: map

Locations:

- `action.yml:294`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.identity }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:350`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.identity }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:351`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.atmos-pro-upload-status }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:356`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:365`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.sha }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:367`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:368`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.branding-logo-image }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:370`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.branding-logo-url }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:371`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.drift-detection-mode-enabled }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:373`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pr-comment }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:374`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.debug }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:375`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pr-comment }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:377`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:379`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:380`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.pr-comment }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:391`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:397`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.sha }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:399`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:400`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.branding-logo-image }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:402`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.branding-logo-url }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:403`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.drift-detection-mode-enabled }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:405`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.debug }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:407`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.drift-detection-mode-enabled }}" appears directly in run: block of step "Atmos Terraform Plan"; move to env: map

Locations:

- `action.yml:415`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Generate Infracost Diff"; move to env: map

Locations:

- `action.yml:544`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Generate Infracost Diff"; move to env: map

Locations:

- `action.yml:544`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Generate Infracost Diff"; move to env: map

Locations:

- `action.yml:549`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Generate Infracost Diff"; move to env: map

Locations:

- `action.yml:549`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Store Component Metadata to Artifacts"; move to env: map

Locations:

- `action.yml:585`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Store Component Metadata to Artifacts"; move to env: map

Locations:

- `action.yml:585`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.drift-detection-mode-enabled }}" appears directly in run: block of step "Publish Summary or Generate GitHub Issue Description for Drift Detection"; move to env: map

Locations:

- `action.yml:593`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.drift-detection-mode-enabled }}" appears directly in run: block of step "Publish Summary or Generate GitHub Issue Description for Drift Detection"; move to env: map

Locations:

- `action.yml:611`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a3c28b2..184bb8f 100644
--- a/action.yml
+++ b/action.yml
@@ -22,7 +22,7 @@ inputs:
   atmos-pro-base-url:
     description: The base URL of Atmos Pro
     required: false
-    default: "https://atmos-pro.com"    
+    default: "https://atmos-pro.com"
   atmos-pro-upload-status:
     description: "If set atmos will upload the plan result to the pro API"
     required: false
@@ -54,10 +54,7 @@ inputs:
     default: 'false'
     required: false
   token:
-    description:
-      Used to pull node distributions for Atmos from Cloud Posse's GitHub repository. Since there's a default, this is typically
-      not supplied by the user. When running this action on github.com, the default value is sufficient. When running on
-      GHES, you can pass a personal access token for github.com if you are experiencing rate limiting.
+    description: Used to pull node distributions for Atmos from Cloud Posse's GitHub repository. Since there's a default, this is typically not supplied by the user. When running this action on github.com, the default value is sufficient. When running on GHES, you can pass a personal access token for github.com if you are experiencing rate limiting.
     default: ${{ github.server_url == 'https://github.com' && github.token || '' }}
   skip-checkout:
     description: "Disable actions/checkout. Useful for when the checkout happens in a previous step and file are modified outside of git through other actions"
@@ -88,33 +85,48 @@ outputs:
   has-changes:
     description: "Whether the plan has changes. Value is string 'true' or 'false'"
     value: "${{ steps.atmos-plan.outputs.changes }}"
-
-
 runs:
   using: "composite"
   steps:
     - name: Checkout
       if: ${{ inputs.skip-checkout != 'true' }}
       uses: actions/checkout@v4
       with:
         ref: ${{ inputs.sha }}
-
     - name: Set atmos cli config path vars
       shell: bash
+      env:
+        ATMOS_CONFIG_PATH_INPUT: ${{ inputs.atmos-config-path }}
       run: |-
-        echo "ATMOS_CLI_CONFIG_PATH=$(realpath ${{ inputs.atmos-config-path }})" >> $GITHUB_ENV
-
+        safe_path=$(printf '%s' "$ATMOS_CONFIG_PATH_INPUT" | tr -d '\n\r')
+        echo "ATMOS_CLI_CONFIG_PATH=$(realpath "$safe_path")" >> $GITHUB_ENV
     - name: Install Atmos
       if: ${{ inputs.atmos-version != '' }}
       uses: cloudposse/github-action-setup-atmos@v2
       with:
         atmos-version: ${{ inputs.atmos-version }}
         token: ${{ inputs.token }}
         install-wrapper: false
-
     - name: Get atmos settings
       id: atmos-settings
       uses: cloudposse/github-action-atmos-get-setting@v2
       with:
         # Here we do not process-templates because that requires terraform. Which we install after fetching the version
         # processing templates here can cause an issue where cached terraform versions conflict with the version we want to install
@@ -201,9 +213,12 @@ runs:
             stack: ${{ inputs.stack }}
             settingsPath: settings.integrations.github.gitops.artifact-storage.cosmos-endpoint
             outputPath: cosmos-endpoint
-
     - name: Add Terraform and OpenTofu to Aqua
       shell: bash
+      env:
+        ATMOS_TERRAFORM_VERSION: ${{ fromJson(steps.atmos-settings.outputs.settings).terraform-version }}
+        ATMOS_OPENTOFU_VERSION: ${{ fromJson(steps.atmos-settings.outputs.settings).opentofu-version }}
+        INPUT_DEBUG: ${{ inputs.debug }}
       run: |
         cat << EOF > aqua.yaml
         registries:
@@ -214,29 +229,28 @@ runs:
         EOF
 
         # Add Terraform if specified
-        if [[ "${{ fromJson(steps.atmos-settings.outputs.settings).terraform-version }}" != "" && "${{ fromJson(steps.atmos-settings.outputs.settings).terraform-version }}" != "null" ]]; then
-          VERSION="${{ fromJson(steps.atmos-settings.outputs.settings).terraform-version }}"
+        if [[ "$ATMOS_TERRAFORM_VERSION" != "" && "$ATMOS_TERRAFORM_VERSION" != "null" ]]; then
+          VERSION="$ATMOS_TERRAFORM_VERSION"
           if [[ ! "$VERSION" =~ ^v ]]; then
             
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, script-injection, static-inline-injection, prior-fix

**Notes:**

All changes are in action.yml.

- Pinning: every action that was referenced by a tag is now pinned to its full commit SHA, with the tag kept in a comment. The SHAs came from lookup_action_sha: checkout, setup-atmos, atmos-get-setting, configure-aws-credentials (x2), cache, terraform-plan-storage (x2), infracost setup and upload-artifact.
- Script injection: every `${{ }}` expression inside a run: block now goes through the step's env: block. That covers the inputs, the steps.vars and steps.atmos-plan outputs, the fromJson settings, and github.repository_owner, event.repository.name and job. File paths are now double-quoted wherever they are used.
- Plan step: the command used to be built from strings that were expanded unquoted, plus `$(...)` echo tricks. It now uses bash arrays: base_cmd for identity, atmos_pro_flags, output_flags for `--output <file>` and patch_flags for `-patch`, plus a LOG_LEVEL variable. Each argument stays separate, and empty flags add no argument.
- Env and output writes: ATMOS_CLI_CONFIG_PATH and ATMOS_BASE_PATH are resolved with realpath first, then stripped of newlines with `printf | tr -d '\n\r'` before being written to GITHUB_ENV. The Define Job Variables outputs and the plan_file / plan_file_json results are stripped the same way before being written to GITHUB_OUTPUT.
- Exit status: the step now runs `exit "$PLAN_RESULT"` only when the value is set. When it is empty it exits 0, which is what the original bare `exit` did.
- Small leftover from the previous harden: removed trailing whitespace on the atmos-pro-base-url default. I left the token description as it was, since that change was only formatting.

Nothing was run or tested.

