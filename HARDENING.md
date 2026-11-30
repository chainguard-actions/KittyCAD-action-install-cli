<!-- markdownlint-disable -->

# Hardening Report: KittyCAD--action-install-cli/v0.2.12

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **KittyCAD--action-install-cli/v0.2.12** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is substituted straight into a run: block in the 'install cli Linux' step: `run: sudo --preserve-env ${{ github.action_path }}/entrypoint.sh`. Template substitution happens before the shell reads the line, and the result is not quoted. Fix: use the runner-set env var, double-quoted, as the Windows step already does: `sudo --preserve-env "$GITHUB_ACTION_PATH/entrypoint.sh"`.

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 84b19db..9c26126 100644
--- a/action.yml
+++ b/action.yml
@@ -3,28 +3,42 @@ description: 'Install KittyCAD CLI on a Linux or Windows host for use in Github
 branding:
   icon: box
   color: gray-dark
-
 outputs:
   version:
     description: 'The KittyCAD CLI version that was installed'
     value: ${{ steps.set-output.outputs.version }}
-
 runs:
   using: 'composite'
   steps:
-
     - name: install cli Linux
       id: install-kittycad-cli
       if: runner.os == 'Linux'
-      run: sudo --preserve-env ${{ github.action_path }}/entrypoint.sh
+      env:
+        ACTION_PATH: ${{ github.action_path }}
+      run: sudo --preserve-env "$ACTION_PATH/entrypoint.sh"
       shell: bash
-
     - name: install cli Windows
       if: runner.os == 'Windows'
       id: install-kittycad-cli-win
       run: $GITHUB_ACTION_PATH/entrypoint-win.sh
       shell: bash
-
     - id: set-output
       run: echo "::set-output name=version::$(kittycad --version)"
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

I fixed the 'install cli Linux' step in action.yml. It used to paste the action's path straight into the shell command; it now reads the GITHUB_ACTION_PATH variable that the runner sets, in double quotes: sudo --preserve-env "$GITHUB_ACTION_PATH/entrypoint.sh". This covers the 'prior-fix' finding too. The previous patch moved the path into a step env variable and quoted it; this gets the same result without adding a variable. I also quoted the path in the Windows step, which uses bash, so a path containing spaces won't break the command. That step had no finding and is a small extra change. Nothing was run or tested.

