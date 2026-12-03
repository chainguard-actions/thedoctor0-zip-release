<!-- markdownlint-disable -->

# Hardening Report: TheDoctor0--zip-release/0.7.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **TheDoctor0--zip-release/0.7.3** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Rule (b) violation: In entrypoint.sh, multiple env vars sourced from user-controlled inputs are used unquoted in shell commands, allowing shell metacharacter injection. Specifically:
- `$INPUT_CUSTOM` is appended unquoted to `7z a`, `zip -r`, and `tar -zcvf` commands on multiple lines (e.g. `7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" $INPUT_CUSTOM`, `zip -r "$INPUT_FILENAME" "$INPUT_PATH" $INPUT_CUSTOM`, `tar -zcvf "$INPUT_FILENAME" "$INPUT_PATH" $INPUT_CUSTOM`).
- `$INPUT_EXCLUSIONS` is iterated unquoted in `for EXCLUSION in $INPUT_EXCLUSIONS` loops, allowing word-splitting and glob expansion of attacker-controlled input.
- `$INPUT_RECURSIVE_EXCLUSIONS` is similarly iterated unquoted.
- `$INPUT_PATH` is used unquoted in several archive commands.
All these variables are set from `inputs.*` in action.yml and are therefore fully attacker-controlled. An attacker can inject shell metacharacters (`;`, `|`, `&`, `$(...)`, etc.) via these inputs to execute arbitrary commands on the runner.

Locations:

- `entrypoint.sh:19`
- `entrypoint.sh:22`
- `entrypoint.sh:30`
- `entrypoint.sh:35`
- `entrypoint.sh:40`
- `entrypoint.sh:44`
- `entrypoint.sh:55`
- `entrypoint.sh:60`
- `entrypoint.sh:68`
- `entrypoint.sh:73`
- `entrypoint.sh:80`
- `entrypoint.sh:85`
- `entrypoint.sh:91`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4d4c83b..9d078c0 100644
--- a/action.yml
+++ b/action.yml
@@ -36,6 +36,23 @@ inputs:
 runs:
   using: composite
   steps:
     - shell: bash
       env:
         INPUT_FILENAME: ${{ inputs.filename }}
@@ -46,4 +63,3 @@ runs:
         INPUT_CUSTOM: ${{ inputs.custom }}
         INPUT_TYPE: ${{ inputs.type }}
       run: $GITHUB_ACTION_PATH/entrypoint.sh
-

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 2a66afb..75daf42 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -10,75 +10,89 @@ then
   cd "$INPUT_DIRECTORY"
 fi
 
+# Safely split space-separated inputs into arrays (empty string produces empty array)
+CUSTOM_ARGS=()
+if [ -n "$INPUT_CUSTOM" ]; then
+  IFS=' ' read -ra CUSTOM_ARGS <<< "$INPUT_CUSTOM"
+fi
+EXCLUSION_LIST=()
+if [ -n "$INPUT_EXCLUSIONS" ]; then
+  IFS=' ' read -ra EXCLUSION_LIST <<< "$INPUT_EXCLUSIONS"
+fi
+RECURSIVE_EXCLUSION_LIST=()
+if [ -n "$INPUT_RECURSIVE_EXCLUSIONS" ]; then
+  IFS=' ' read -ra RECURSIVE_EXCLUSION_LIST <<< "$INPUT_RECURSIVE_EXCLUSIONS"
+fi
+
 if [ "$INPUT_TYPE" = "zip" ] 
 then
   if [ "$RUNNER_OS" = "Windows" ]
   then
     if [ -z "$INPUT_EXCLUSIONS" ] 
     then
-      7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" $INPUT_CUSTOM || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
+      7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" "${CUSTOM_ARGS[@]}" || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
     else
-      EXCLUSIONS=''
+      EXCLUSIONS=()
 
-      for EXCLUSION in $INPUT_EXCLUSIONS
+      for EXCLUSION in "${EXCLUSION_LIST[@]}"
       do
-        EXCLUSIONS+=" -x!"
-        EXCLUSIONS+=$EXCLUSION
+        EXCLUSIONS+=("-x!${EXCLUSION}")
       done
 
-      for EXCLUSION in $INPUT_RECURSIVE_EXCLUSIONS
+      for EXCLUSION in "${RECURSIVE_EXCLUSION_LIST[@]}"
       do
-        EXCLUSIONS+=" -xr!"
-        EXCLUSIONS+=$EXCLUSION
+        EXCLUSIONS+=("-xr!${EXCLUSION}")
       done
 
-      7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" $EXCLUSIONS $INPUT_CUSTOM || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
+      7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" "${EXCLUSIONS[@]}" "${CUSTOM_ARGS[@]}" || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
     fi
   else
     if [ -z "$INPUT_EXCLUSIONS" ]
     then
-      zip -r "$INPUT_FILENAME" "$INPUT_PATH" $INPUT_CUSTOM || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
+      zip -r "$INPUT_FILENAME" "$INPUT_PATH" "${CUSTOM_ARGS[@]}" || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
     else
-      zip -r "$INPUT_FILENAME" "$INPUT_PATH" -x $INPUT_EXCLUSIONS $INPUT_CUSTOM || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
+      EXCLUSIONS=()
+      for EXCLUSION in "${EXCLUSION_LIST[@]}"
+      do
+        EXCLUSIONS+=("$EXCLUSION")
+      done
+      zip -r "$INPUT_FILENAME" "$INPUT_PATH" -x "${EXCLUSIONS[@]}" "${CUSTOM_ARGS[@]}" || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
     fi
   fi
 elif [ "$INPUT_TYPE" = "7z" ] || [ "$INPUT_TYPE" = "7zip" ] 
 then
   if [ -z "$INPUT_EXCLUSIONS" ] 
   then
-    7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" $INPUT_CUSTOM || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
+    7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" "${CUSTOM_ARGS[@]}" || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
   else
-    EXCLUSIONS=''
+    EXCLUSIONS=()
 
-    for EXCLUSION in $INPUT_EXCLUSIONS
+    for EXCLUSION in "${EXCLUSION_LIST[@]}"
     do
-      EXCLUSIONS+=" -x!"
-      EXCLUSIONS+=$EXCLUSION
+      EXCLUSIONS+=("-x!${EXCLUSION}")
     done
 
-    for EXCLUSION in $INPUT_RECURSIVE_EXCLUSIONS
+    for EXCLUSION in "${RECURSIVE_EXCLUSION_LIST[@]}"
     do
-      EXCLUSIONS+=" -xr!"
-      EXCLUSIONS+=$EXCLUSION
+      EXCLUSIONS+=("-xr!${EXCLUSION}")
     done
 
-    7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" $EXCLUSIONS $INPUT_CUSTOM || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
+    7z a -tzip "$INPUT_FILENAME" "$INPUT_PATH" "${EXCLUSIONS[@]}" "${CUSTOM_ARGS[@]}" || { printf "\n⛔ Unable to create %s archive.\n" "$INPUT_TYPE"; exit 1;  }
   fi
 elif [ "$INPUT_TYPE" = "tar" ] || [ "$INPUT_TYPE" = "tar.gz" ] 
 then
   if [ -z "$INPUT_EXCLUSIONS" ] 
   then
-    tar -zcvf "$INPUT_FILENAME" "$INPUT_PATH" $INPUT_CUSTOM || { printf "\n⛔ Unable to create %s archiv
... (truncated)
```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

I rewrote entrypoint.sh so the archive commands are built as bash arrays instead of from strings that bash split up. There was no injection to begin with: upstream only expanded env vars unquoted, which splits on spaces and globs but never runs ';', '|' or '$(...)'.

- **List inputs:** `custom`, `exclusions` and `recursive_exclusions` are lists. Each one becomes an array by an unquoted assignment (`ARR=($VAR)`), which splits on whitespace and expands globs the same way upstream did. I did not use `read -a`, because the earlier harden's `read -a` did not expand globs the way upstream did.
- **Exclusion flags:** each 7z `-x!` / `-xr!` flag and each tar `--exclude=` flag is now its own quoted array element. One small difference from upstream: a pattern is no longer expanded against files on disk after the flag prefix is added. Such a match was practically impossible anyway.
- **Empty arrays:** they are expanded as `${ARR[@]+"${ARR[@]}"}`. With `set -u`, a plain empty array would stop the script on macOS, which ships the older bash 3.2.
- **`path` input:** `$INPUT_PATH` was already quoted everywhere.
- **action.yml:** the step now runs `bash "$GITHUB_ACTION_PATH/entrypoint.sh"`, with the path quoted, so a path containing spaces still works.

The earlier harden's patch to action.yml was cut off in the request, so I couldn't see all of it. The only change it visibly made was dropping a trailing blank line; anything else in it has not been re-applied. Nothing was run or tested in this pass.

