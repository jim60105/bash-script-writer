# ShellSpec testing

## Set up the test

Run ShellSpec from the project root. Inspect `.shellspec` and existing `spec/*_spec.sh` files first. Reuse the project's helpers and license headers. For a new suite, start with one `spec/<name>_spec.sh` per script and group related behaviors with `Describe`. Add `spec/spec_helper.sh` only for shared setup. Keep syntax checks in the project's existing check step if it has one.

Select the interpreter explicitly. `When run script` requires an executable target and uses the ShellSpec shell, so the script's shebang alone does not select Bash or Zsh. Keep the `_spec.sh` suffix for Zsh specs too.

## Test a script through its CLI

Save the Bash example from the skill as `first-line.sh` in the project root and run `chmod +x first-line.sh`. Save the spec below as `spec/first-line_spec.sh`, then run `shellspec --shell bash spec/first-line_spec.sh`. The tests use a fresh directory per example and need no shared helper.

```bash
Describe 'first-line.sh'
  setup() {
    workdir=$(mktemp -d) || return 1
    cd -- "$workdir" || return 1
    printf 'first\nsecond\n' > '-two words.txt'
  }

  cleanup() {
    cd -- "$SHELLSPEC_PROJECT_ROOT" || return 1
    if [ -n "${workdir:-}" ]; then
      rm -rf -- "$workdir"
    fi
  }

  Before 'setup'
  After 'cleanup'

  It 'reads just the first line from a filename starting with a dash'
    When run script "$SHELLSPEC_PROJECT_ROOT/first-line.sh" '-two words.txt'
    The status should be success
    The output should equal 'first'
  End

  It 'reports usage when the filename is missing'
    When run script "$SHELLSPEC_PROJECT_ROOT/first-line.sh"
    The status should equal 2
    The stderr should include 'Usage:'
  End

  It 'propagates a read failure from head'
    Mock head
      printf 'read failed\n' >&2
      exit 7
    End
    When run script "$SHELLSPEC_PROJECT_ROOT/first-line.sh" '-two words.txt'
    The status should equal 7
    The stderr should equal 'read failed'
  End
End
```

## Adapt the cases

- Start with a real success path. Test boundaries that change behavior, such as an empty input, an unmatched glob, or a final line without a newline. For file writers, assert the resulting contents and verify that a failure leaves the original intact.
- Use `Mock` for network calls and for controlled command failures. Give the mock a distinctive error and status. In the example, the input must exist or the shell will fail the redirection before invoking `head`. Avoid replacing the whole `PATH`, which can break the test runner itself.
- Use `Data` for stdin and `Parameters` for repeated cases with different expected results. Use `Include` with `When call` for sourceable functions. Check for top-level side effects before sourcing.
- To diagnose failures, run the focused spec with `--format documentation` and temporarily add `Dump` after `When` to inspect status and streams.

## Check coverage

Use `When run script` for CLI behavior and `When run source` for sourcing. Invoking a separate interpreter with `When run bash` or `When run zsh` bypasses ShellSpec's script coverage instrumentation. Test an actual shebang separately if it is part of the contract.

Run the affected specs first. When measuring suite coverage, use the command for the target shell from the project root:

```bash
# Bash
shellspec --shell bash --kcov

# Zsh: include .zsh files in addition to the default .sh filter.
shellspec --shell zsh --kcov --kcov-options '--include-pattern=.sh,.zsh'
```

Adapt the inclusion pattern for `.bash` or extensionless scripts. Inspect the report for the script under test before comparing coverage with the target. If kcov is missing, the interpreter is unsupported, or the target is absent, report coverage as unmeasured. Passing specs alone do not establish coverage.
