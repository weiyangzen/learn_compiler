# Research: sources/rust/src/tools/run-make-support/src/lib.rs

## Purpose
This is the public facade for the run-make support library. It organizes modules and re-exports helpers so tests can import a compact API.

## Important APIs/Data Structures
It declares modules for command execution, assertions, diffs, environment, external tools, filesystem, paths, running binaries, scoped runs, strings, symbols, targets, and utilities. It re-exports key builders like `rustc`, `rustdoc`, `cc`, `clang`, `llvm_*`, and helpers like `assert_contains`, `diff`, `run`, `path`, and target predicates.

## Control Flow
There is no runtime control flow beyond module initialization. The file defines crate warnings, module visibility, and re-export aliases. Filesystem helpers are internally named `fs` but exposed as `rfs` to avoid colliding with `std::fs`.

## Dependencies
It depends on all sibling modules and re-exports third-party crates `bstr`, `gimli`, `libc`, `object`, `regex`, `rustdoc_json_types`, `serde_json`, `similar`, `tempfile`, and `wasmparser`.

## Integration Points
Run-make test programs use this facade as their stable import surface. The facade also enforces naming conventions, such as `rfs` for filesystem wrappers.

## Risks
Re-export changes are high blast radius because many tests may depend on names imported from this root. The `#![warn(unreachable_pub)]` lint helps keep public API intentional.

## Test/Build Signals
Crate compilation validates that all modules and re-exports resolve. Downstream run-make tests are the primary integration signal.
