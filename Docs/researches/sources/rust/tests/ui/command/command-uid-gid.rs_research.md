# Research: sources/rust/tests/ui/command/command-uid-gid.rs

## Purpose
This Rust UI test covers std::process::Command behavior across process-spawning and Unix extension APIs. It is a compile-pass/run-pass regression fixture centered on `main`, `run` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`, `run`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Process APIs under test include `std::process::Command` plus Unix `CommandExt` hooks when imported.

## Control Flow
The `main` routine either dispatches on subprocess arguments or constructs `Command` values, then asserts status, stdout/stderr, UID/GID, current-directory, or exec/pre-exec behavior. The important paths are the parent process setup path, child process execution path, and expected OS-error path.

## Dependencies
- Direct imports or extern crates: `std::process::Command`, `std::os::unix::prelude::*`, `libc`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; nightly feature gates: rustc_private; host operating-system process APIs; Unix-specific process extensions and `libc`.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `run-pass`, `ignore-android`, `ignore-fuchsia no '/bin/sh', '/bin/ls'`, `ignore-tvos `Command::uid/gid` requires fork, which is prohibited`, `ignore-watchos `Command::uid/gid` requires fork, which is prohibited`, `needs-subprocess`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; host OS policy and process semantics can make run-pass behavior platform-sensitive.

## Test/Build Signals
Compiletest directives: `run-pass`, `ignore-android`, `ignore-fuchsia no '/bin/sh', '/bin/ls'`, `ignore-tvos `Command::uid/gid` requires fork, which is prohibited`, `ignore-watchos `Command::uid/gid` requires fork, which is prohibited`, `needs-subprocess`. Feature gates: `rustc_private`. Build signal: the test must compile and execute successfully under compiletest.
