# Zsh overrides

## Entry point

Use `#!/usr/bin/env zsh` for a new standalone script. Retain an existing `#!/bin/zsh` if the project requires it. Apply the same project header policy as for Bash. For a plugin or autoloaded function, keep the host's entry point and localize option changes inside the function.

Example: print up to five recent regular log files, newest first. An empty directory produces no output and exits successfully.

```zsh
#!/usr/bin/env zsh
main() {
    emulate -L zsh
    setopt ERR_EXIT NO_UNSET PIPE_FAIL
    local file
    for file in ./*.log(.Nom[1,5]); do
        print -r -- "$file"
    done
}

if [[ $ZSH_EVAL_CONTEXT == toplevel ]]; then
    main "$@"
fi
```

Use `emulate -L zsh` inside the function to localize option changes. The guard is for a file that can be executed or sourced. Do not add it around code meant to run on sourcing.

## Bash assumptions to check

| Topic | Zsh behavior under native options |
| --- | --- |
| Arrays | Index from 1. Use `"${items[@]}"` to pass each element as a separate argument. |
| Expansion | Unquoted scalars do not split on whitespace by default. Use `${=value}` only for deliberate word splitting. |
| Globs | An unmatched pattern raises an error. In `(.Nom[1,5])`, `.` selects regular files, `N` allows no matches, `om` orders by modification time, and `[1,5]` limits results. |
| Script location | Capture `${0:A:h}` at file scope. Inside functions `$0` can be the function name. Bash's `BASH_SOURCE` is unavailable. |
| Names | `path` is tied to `PATH`, and `status` is read-only. Choose names such as `input_file` and `exit_code`. |
| Output | Use `print -r -- "$value"` for literal data. Use `print -P` only with trusted prompt escapes, e.g. `print -P '%F{red}Error%f' >&2`. |
| Prompts | Use `read 'answer?Continue? '` to prompt. `read -p` reads from a coprocess. |
| Cleanup | An `EXIT` trap set inside a function runs on function return. For process-wide cleanup, register it at file scope inside the execution guard and keep the path in scope. |

## Native idioms

- Use `**/*(.NLm+10)` for recursive regular files larger than 10 MiB. Limit recursion to the intended directory.
- Use `parts=( "${(@s:,:)value}" )` to split a simple comma-delimited string, `joined=${(j:, :)parts}` to join, `${(o)parts}` to sort, and `${(u)parts}` to remove duplicates. Use a CSV parser for quoted fields.
- Check the divisor before `ratio=$(( width / 1.0 / height ))`. Assignment avoids the false exit status of an arithmetic command whose value is zero. Load `zsh/mathfunc` for `sqrt` and `zsh/datetime` for `strftime`.
- For long options use `zparseopts` from `zsh/zutil`. For example, `zparseopts -D -E -F -- h=opt_help -help=opt_help o:=opt_output -output:=opt_output || return 2` handles `-h`, `--help`, `-o VALUE`, and `--output VALUE` inside a function.

For ShellSpec, make the standalone script executable (`chmod +x recent.zsh`), pass `--shell zsh`, and use the target's actual path, e.g. `When run script "$SHELLSPEC_PROJECT_ROOT/recent.zsh"`. Keep Bash-only syntax out of shared test helpers.
