# Research: sources/rust-clippy/tests/ui/wildcard_imports_cfgtest.rs

## Purpose
Check-pass test proving wildcard imports are ignored when compiling the crate as a test harness with `--test` and cfg test behavior.

## Important APIs/Data Structures
Primary lint: `clippy::wildcard_imports`. Defines `foofoo` and nested `outer::inner` importing `super::super::*`.

## Control Flow
No diagnostics are expected; the wildcard import appears in a test-compiled context.

## Dependencies
Uses compile flag `--test` and Clippy UI check-pass mode.

## Integration Points
Protects test-module exceptions for wildcard imports.

## Risks
If the lint ignores cfg-test context, it would create noise in test modules.

## Test/Build Signals
`//@check-pass` and `//@compile-flags: --test` require clean compilation.
