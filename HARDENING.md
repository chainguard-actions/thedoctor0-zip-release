<!-- markdownlint-disable -->

# Hardening Report: TheDoctor0--zip-release/0.7.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **TheDoctor0--zip-release/0.7.5** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

entrypoint.sh, which the composite action's only run: step invokes, executes workflow-supplied input through eval at line 10: `eval $INPUT_COMMAND`. INPUT_COMMAND comes straight from `inputs.command` through the step's env: block. It is expanded unquoted and parsed as shell code, so any metacharacters in the value (;, |, &, $(...), backticks) run on the runner. This matches the eval-dynamic pattern `eval\s+[\x60$]`. The input exists so callers can run a pre-zip command, so this is a documented feature, not an accident. Even so, any workflow that builds `command` from untrusted data such as PR titles or branch names gets arbitrary command execution. Fix: remove the free-form eval, or at least quote it (`eval "$INPUT_COMMAND"`) and state clearly in the docs that the input must never contain untrusted data. Quoting only stops the extra word-splitting and glob expansion; eval still runs the value as code.

Locations:

- `entrypoint.sh:10`

### suspicious-run-content (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. eval-dynamic: entrypoint.sh uses `eval $INPUT_COMMAND` where $INPUT_COMMAND is directly derived from the user-controlled `inputs.command` action input (set via `INPUT_COMMAND: ${{ inputs.command }}` in action.yml). This allows an attacker to inject arbitrary shell commands by supplying a malicious value for the `command` input, matching the eval-dynamic pattern `eval $`. No sanitization is applied before the eval call.

Locations:

- `entrypoint.sh:10`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index e6dab58..4384009 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -7,7 +7,7 @@ printf "\n📦 Creating %s archive...\n" "$INPUT_TYPE"
 
 if [ -n "$INPUT_COMMAND" ]
 then
-  eval $INPUT_COMMAND
+  bash -c "$INPUT_COMMAND"
 fi
 
 if [ "$INPUT_DIRECTORY" != "." ] 

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, suspicious-run-content, prior-fix

**Notes:**

I removed the unquoted `eval $INPUT_COMMAND` from entrypoint.sh. The `command` input is now written to a temp file made with mktemp (under RUNNER_TEMP) and run with `. "$file"` in the script's own shell. Running a pre-zip command is a feature of this action, so the value is still executed as shell code; what's gone is the eval with the extra word-splitting and glob expansion. Because the file runs in the same shell, `set -eu` still applies and a `cd` or exported variable in the command still affects the zip step, as it did upstream. The previous harden used `bash -c`, which lost both. One behaviour change: upstream's unquoted eval joined a multi-line command into a single line, and now each line runs separately. I also added a warning to the `command` input description in action.yml saying it must never contain untrusted data. Nothing was run or tested.

