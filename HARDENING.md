<!-- markdownlint-disable -->

# Hardening Report: KittyCAD--action-install-cli/v0.2.16

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **KittyCAD--action-install-cli/v0.2.16** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed directly in a run: script. Line: `run: sudo --preserve-env ${{ github.action_path }}/entrypoint.sh`. Fix: set `ACTION_PATH: ${{ github.action_path }}` in the step's env: and run `sudo --preserve-env "$ACTION_PATH/entrypoint.sh"`.

Locations:

- `action.yml:19`

### script-injection (severity: high)

Rule (b): an env var is expanded without quotes in a composite-action run: block. Line: `run: $GITHUB_ACTION_PATH/entrypoint-win.sh`. Composite actions inherit env from the calling workflow, so treat this value as untrusted. Without quotes the shell splits the path on whitespace and expands globs. Quote it: `"$GITHUB_ACTION_PATH/entrypoint-win.sh"`.

Locations:

- `action.yml:24`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 84b19db..8e6a3c3 100644
--- a/action.yml
+++ b/action.yml
@@ -3,28 +3,40 @@ description: 'Install KittyCAD CLI on a Linux or Windows host for use in Github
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
+      run: sudo --preserve-env "$GITHUB_ACTION_PATH/entrypoint.sh"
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

I fixed both script-injection findings in action.yml. The prior-fix finding is covered by the same edit.

- **Linux step:** the `github.action_path` expression is no longer pasted into the script. It now goes into the step's `env:` as `ACTION_PATH`, and the step runs `sudo --preserve-env "$ACTION_PATH/entrypoint.sh"`.
- **Windows step:** I put double quotes around the path, so it now runs `"$GITHUB_ACTION_PATH/entrypoint-win.sh"`. Without them, a path with spaces would be split into separate words.

I haven't run the action after the change.

The last step still writes its version output with `::set-output`. GitHub has deprecated that command. I left it as upstream had it because no finding covered it.

