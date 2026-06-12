# Research: sources/rust/compiler/rustc_codegen_gcc/.github/workflows/failures.yml

## Purpose
This workflow runs tests for known failing rustc/UI cases and checks that expected failures do not become unexpected compiler panics.

## Important APIs/Data Structures
It defines a libgccjit matrix for current, no-int128, and GCC 12 paths. Matrix fields include artifact names, branches, extra flags, and environment fragments.

## Control Flow
The job sets up the toolchain, installs libgccjit or downloads a GCC package, writes `config.toml`, prepares dependencies with optional GCC 12 patches, runs failing rustc tests for non-GCC12 variants, summarizes `test result` lines, then runs failing UI pattern tests and fails on unexpected ICE text.

## Dependencies
It depends on GitHub Actions, Ubuntu 24.04, rustup, Cargo, ripgrep, ninja, `./y.sh`, apt `libgccjit-12-dev`, and downloaded GCC artifacts.

## Integration Points
It complements the main CI by validating the expected-failure lists and guarding against internal compiler errors in those tests.

## Risks
The file comments note duplication with `ci.yml`. GCC 12 test execution is mostly disabled by `if` guards. The matrix contains unused-looking artifact branch metadata in this file, so changes to artifact sourcing can drift.

## Test/Build Signals
The important signals are nonzero exit from failing-test invocations, `rg "test result"` summary output, and absence of `the compiler unexpectedly panicked` in UI-pattern logs.
