# Bash Script Writer

**English** · [正體中文](README.zh.md)

Bash Script Writer is an Agent Skill that helps AI coding assistants write and review Bash and Zsh scripts. It guides the assistant in choosing syntax the target system supports and preserving the behavior other programs rely on.

## Why install it?

With the skill installed, you can ask for a change without repeating your requirements for shell compatibility and safe testing each time.

Before using a newer shell feature, the assistant checks the oldest version the project supports. When it's time to test the change, the assistant uses disposable inputs to keep production data out of the test run.

## What to expect

### Writing a new script

Bash is the default for new standalone scripts. If Zsh would make the code substantially simpler, the assistant explains the tradeoffs and asks for approval before switching.

### Reviewing a script

A review leaves the script unchanged. The assistant reads the code without running it and points out where a failure could occur. Each finding should explain what would trigger the problem and suggest a fix.

### Modifying an existing script

Before editing, the assistant checks how other programs use the script. Unless the request changes the command-line interface, callers should be able to pass the same arguments and rely on the same exit codes.

A change to the working directory can cause the same relative path to point to a different file. The assistant checks where the script resolves those paths so callers can keep using the same filenames.

Some callers read the script's output as data. To keep error messages out of those results, the assistant sends them to a separate output stream called standard error.

### Checking a change

The assistant checks the expected behavior and a relevant failure case. For scripts that write files, the assistant also inspects what changed on disk. The final report lists the checks that ran and flags anything the assistant couldn't verify safely.

## How the skill works

The [core instructions](SKILL.md) tell the assistant to check how the project launches each script. A build tool can override the shell named on the first line of a script. When that happens, the shell chosen by the build tool determines which syntax will work.

For Zsh tasks, the assistant also reads the [Zsh guide](references/zsh.md). It covers places where familiar Bash syntax behaves differently in Zsh. For instance, when a filename pattern matches nothing, Bash normally passes the pattern to the command as literal text. Zsh raises an error before the command runs.

### How the assistant chooses tests

For a small helper script in a larger application, the assistant uses the project's existing checks. When ShellCheck is available, the assistant also uses it to find common mistakes in Bash code without executing the script.

When shell scripts are the main product, the skill recommends ShellSpec, a testing framework for shell scripts. The assistant also uses ShellSpec if the project already has a ShellSpec suite or if you explicitly ask for shell tests.

In those cases, the assistant reads the [ShellSpec guide](references/testing-shellspec.md) for instructions on isolating tests and measuring coverage. The target is for tests to exercise at least 85% of the code. If coverage can't be measured, the assistant reports that limitation.

## Installation

To install the skill for one project, run the following command from the project directory. You'll need Node.js, npm, and a coding assistant that supports Agent Skills.

```sh
npx skills add jim60105/bash-script-writer
```

Select your coding assistant when prompted. To make the skill available across projects under the same account, add `-g` to the command.

## License

Copyright © 2026 Jim Chen.

Permission is granted to copy, distribute and/or modify Bash Script Writer, including its instructions and reference guides, under the terms of the [GNU Free Documentation License](LICENSE), Version 1.3 or any later version published by the Free Software Foundation (`GFDL-1.3-or-later`), with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
