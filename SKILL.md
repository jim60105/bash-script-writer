---
name: bash-script-writer
description: >-
  Writes, reviews, debugs, and tests Bash and Zsh scripts. Use for shell scripting
  tasks such as choosing Bash or Zsh, fixing .sh, .bash, or .zsh files, handling
  quoting, pipelines, cleanup traps, file processing or API calls, and writing
  ShellSpec tests (spec/*_spec.sh). Skip routine terminal commands unrelated to
  script development.
license: GFDL-1.3-or-later
metadata:
  author: Jim@ChenJ.im
---

# Bash Script Writer

## Workflow

1. Identify the interpreter, target platform, caller, and expected behavior. Check how the project invokes the script and tests it.
2. Choose the shell below. For any Zsh work, including reviews, read [Zsh overrides](references/zsh.md). Skip that reference for Bash.
3. For a review, report concrete failures with locations, triggering inputs, and fixes. Do not rewrite or execute the script just to review it. For a change, preserve the existing CLI, output streams, exit codes, and working directory unless the task changes them.
4. Apply the relevant conventions below. Decide whether to use ShellSpec, then verify the change and report the checks run and any limitations.

## Choose the shell

- Keep the interpreter of an existing script. An explicit invocation such as `sh job.sh` overrides its shebang. Check the configured shell for Make recipes, Dockerfile `RUN`, and CI steps. If the caller requires POSIX `sh`, keep the code POSIX-compatible; do not assume Bash is available.
- Use Zsh when requested or inherent to the task, such as a Zsh completion, plugin, or `.zshrc` function.
- Default to Bash for new standalone scripts. Prefer it for portability and ShellCheck support. Check the minimum version: stock macOS Bash 3.2 lacks associative arrays and `mapfile`.
- Propose Zsh only when the target has it and specific features remove substantial complexity. Examples include sorting and filtering globs by metadata, native floating-point math, or parsing long options with `zparseopts`. Explain the concrete savings and the installation and linting tradeoffs. Ask before switching; without confirmation, use Bash.

## Write or edit a script

### Script headers

Follow the target project's license and header conventions. Preserve existing attribution. For a new Bash or Zsh script that needs an author credit, fill in the header when writing the script:

1. Use the name and email the user specifies. For missing fields, run `git config --get user.name` for `{AUTHOR_NAME}` and `git config --get user.email` for `{AUTHOR_EMAIL}` in the target project directory.
2. If Git is unavailable or a value is missing, blank, or ambiguous, ask the user for the unresolved fields. Never guess an identity.
3. Replace `{YEAR}` with the current year. Write the resolved values directly into the header. Do not leave placeholders or add Git lookups to the generated script.

Use the following template only for projects licensed under GPL-3.0-or-later. Place it after the shebang and follow it with a brief description and usage instructions.

```bash
# Copyright (C) {YEAR} {AUTHOR_NAME} <{AUTHOR_EMAIL}>, licensed under GPL-3.0-or-later
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program. If not, see <https://www.gnu.org/licenses/>.
```

### Bash entry point

Put utility and processing functions before `main`. Validate arguments before expanding positional parameters. Keep executable-only setup, including shell options and traps, inside the entry-point guard when the file can be sourced.

Example: `first-line.sh 'two words.txt'` prints the first line of the named file. Without a filename it writes usage to stderr and exits with status 2.

```bash
#!/usr/bin/env bash
# Print the first line of one file.
main() {
    if (( $# != 1 )); then
        printf 'Usage: %s FILE\n' "$0" >&2
        return 2
    fi
    head -n 1 < "$1"
}

if [[ ${BASH_SOURCE[0]} == "$0" ]]; then
    set -Eeuo pipefail
    main "$@"
fi
```

### Failure modes to check

- **Lost failures:** `set -e` is suppressed in conditions, including inside functions called as conditions. Check critical commands explicitly. Separate `local result` from `result=$(command)` so the declaration cannot mask failure. Use `${var:-}` only when an unset or empty value is valid.
- **Argument boundaries:** Quote `"$var"`, `"$@"`, and `"${args[@]}"`. Use Bash arrays for command arguments, `[[ ... ]]` for tests, and `(( ... ))` for arithmetic. Remember that `(( count++ ))` returns failure when the old value is zero.
- **File names:** Process inputs relative to the caller's working directory. Locate bundled resources relative to the script, e.g. `script_dir=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)`. Use `--` where supported or `./` prefixes for leading dashes. Use `nullglob` for loops that should skip unmatched patterns. Use `while IFS= read -r line` for text and NUL delimiters for arbitrary paths.
- **Diagnostics:** Check required commands with `command -v` before processing. Send actionable errors to stderr and return nonzero. Reserve stdout for results. For terminal diagnostics use red for errors, yellow for warnings, and gray for information; use `printf` with a fixed format and Bash `$'\033[0;31m'`-style escapes. Reset colors and omit them when redirected.
- **API calls:** Read credentials from environment variables, keep them out of logs and traces, respect rate limits, and handle HTTP errors. Default to GET unless the user explicitly requests another method.
- **Partial writes:** Stage replacement files in the destination directory and rename only on success. For scratch files, create the file before registering cleanup. Keep the path in scope until the trap runs. Merge with existing traps rather than overwriting them.

```bash
# Inside the executable entry point, at top level with strict mode active.
tmpfile=$(mktemp)
trap 'rm -f -- "$tmpfile"' EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
```

## Choose tests and verify changes

Use ShellSpec for shell-first projects, for existing ShellSpec suites, or when the user asks for shell tests. In those cases read [ShellSpec testing](references/testing-shellspec.md) and target at least 85% coverage. For a small helper in another language's project, use existing project checks without adding a test framework. If unsure, start with lightweight checks.

1. For Bash, run `bash -n path/to/script.sh` and `shellcheck path/to/script.sh` when ShellCheck is installed. For Zsh use `zsh -n path/to/script.zsh`; ShellCheck does not support Zsh. Check embedded snippets in their actual host context.
2. Exercise the changed behavior and a relevant error path with disposable inputs. Check output, status, and file changes. Use `--help` only after confirming it exits before side effects. Do not run untrusted code or use live credentials or production data for smoke tests. If no safe runtime check exists, report that limit.
3. Run the affected project tests. Fix failures and rerun the affected checks. Resolve ShellCheck findings; suppress only a specific false positive with a reason next to the directive.
