# Research: sources/rust/tests/ui/debuginfo/windows_gnu_split_debuginfo_off.rs

## Purpose
This check-pass test verifies that `-Csplit-debuginfo=off` is accepted for several Windows GNU and GNU LLVM targets when compiling a `cdylib`.

## Important APIs/Data Structures
The crate is `#![no_core]`/`#![no_std]` and contains no items beyond feature setup; the target matrix is the important structure.

## Control Flow
There is no runtime flow. Each revision compiles the minimal crate for one Windows GNU-family target.

## Dependencies
It requires target-specific LLVM components for aarch64 or x86 and excludes the GCC backend.

## Integration Points
The test integrates split-debuginfo option validation, Windows GNU target specifications, revision testing, and no-core compilation.

## Risks
Target availability drives whether revisions can run. Any platform policy change for split debuginfo may require updating expected pass/fail behavior.

## Test/Build Signals
All listed revisions should compile successfully with `--crate-type cdylib -Csplit-debuginfo=off`.
