# Research: sources/rust/src/tools/run-make-support/src/run.rs

## Purpose
This module provides convenience helpers for running built binaries from run-make test directories, including remote runner support and dynamic-library path setup.

## Important APIs/Data Structures
Public APIs are `run`, `run_with_args`, `run_fail`, and `cmd`. Internal `run_common` builds the command. `split_maybe_args` parses the `RUNNER` environment into command/args.

## Control Flow
`run_common` builds a binary path under `cwd`, then chooses execution through `REMOTE_TEST_CLIENT`, `RUNNER`, or direct execution. It appends requested args, composes the target dynamic-library path from cwd, `TARGET_EXE_DYLIB_PATH`, and the existing path variable named by `LD_LIB_PATH_ENVVAR`, sets `LC_ALL=C`, prints the command, and returns a `Command`.

## Dependencies
It depends on `Command`, `CompletedProcess`, `cwd`, `env_var`, and std env/ffi/path APIs.

## Integration Points
Tests use these helpers after compiling binaries with rustc. Remote execution integrates with `remote-test-client` by invoking `remote-test-client run 0 <binary>`.

## Risks
`split_maybe_args` is noted as not a full shell parser, so complex `RUNNER` values can misparse. Remote execution currently sends zero support files, limiting tests that need extra files on the remote target.

## Test/Build Signals
Successful binary execution returns `CompletedProcess`; failures panic or are expected through `run_fail`. The emitted `running: ...` line helps diagnose runner composition.
