<!-- markdownlint-disable -->

# Hardening Report: KittyCAD--action-install-cli/v0.2.21

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **KittyCAD--action-install-cli/v0.2.21** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly inside a run: script in the 'install cli Linux' step: `run: sudo --preserve-env ${{ github.action_path }}/entrypoint.sh`. The value is pasted into the script text before the shell runs, and it is not quoted. Fix: use the runner-provided env var and quote it, e.g. `sudo --preserve-env "$GITHUB_ACTION_PATH/entrypoint.sh"` (the Windows step already uses $GITHUB_ACTION_PATH).

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 57e1f42..3edc02f 100644
--- a/action.yml
+++ b/action.yml
@@ -3,28 +3,40 @@ description: 'Install Zoo CLI on a Linux or Windows host for use in Github workf
 branding:
   icon: box
   color: gray-dark
-
 outputs:
   version:
     description: 'The Zoo CLI version that was installed'
     value: ${{ steps.set-output.outputs.version }}
-
 runs:
   using: 'composite'
   steps:
-
     - name: install cli Linux
       id: install-zoo-cli
       if: runner.os == 'Linux'
-      run: sudo --preserve-env ${{ github.action_path }}/entrypoint.sh
+      run: sudo --preserve-env "$GITHUB_ACTION_PATH/entrypoint.sh"
       shell: bash
-
     - name: install cli Windows
       if: runner.os == 'Windows'
       id: install-zoo-cli-win
       run: $GITHUB_ACTION_PATH/entrypoint-win.sh
       shell: bash
-
     - id: set-output
       run: echo "::set-output name=version::$(zoo --version)"
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

In action.yml, the 'install cli Linux' step pasted ${{ github.action_path }} straight into its run: script without quotes. It now runs sudo --preserve-env "$GITHUB_ACTION_PATH/entrypoint.sh", using the path the runner already provides, in quotes. This is the same change the previous harden made, so the prior-fix finding is covered too. The previous patch also deleted some blank lines; I left those alone because they don't affect security. The Windows step already used $GITHUB_ACTION_PATH and is unchanged. Nothing was run to test the change.

