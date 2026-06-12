# Research: sources/rust/compiler/rustc_codegen_cranelift/test.sh

## Purpose
This shell wrapper preserves a legacy or convenient test entry point by delegating to `y.sh test`.

## Important APIs/Data Structures
The only interface is the executable script itself. It uses `exec ./y.sh test "$@"` to replace the shell process with the real command.

## Control Flow
Execution enters `/bin/sh`, then immediately execs `./y.sh` with subcommand `test` and forwards all arguments.

## Dependencies
It depends on a sibling `y.sh` script and a POSIX-compatible shell.

## Integration Points
Developers or CI jobs can call `test.sh` as a stable shortcut while the real build-system entry point remains `y.sh`.

## Risks
The script assumes the current working directory is the cg_clif repository root. If `y.sh` is missing or not executable, this wrapper fails directly.

## Test/Build Signals
Running `./test.sh --help` or any normal test argument should behave like `./y.sh test ...`.
