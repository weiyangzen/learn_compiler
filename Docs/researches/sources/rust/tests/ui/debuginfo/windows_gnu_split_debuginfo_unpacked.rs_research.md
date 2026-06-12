# Research: sources/rust/tests/ui/debuginfo/windows_gnu_split_debuginfo_unpacked.rs

## Purpose
This UI test verifies that `-Csplit-debuginfo=unpacked` is rejected as unstable on Windows GNU-family targets.

## Important APIs/Data Structures
The file is a minimal no-core crate with a revision matrix for Windows GNU, GNU LLVM, and UWP target triples.

## Control Flow
The crate has no executable items. The test harness recompiles it per target revision and checks option diagnostics.

## Dependencies
It depends on rustc option validation, Windows target specifications, required LLVM backends, and `#![feature(no_core)]`.

## Integration Points
The test covers the split-debuginfo stability gate for unpacked mode on non-MSVC Windows targets.

## Risks
Stabilization or target support changes will invalidate the expected error. Backend filtering must remain to avoid unrelated GCC backend failures.

## Test/Build Signals
Expected signal is an error that `-Csplit-debuginfo=unpacked` is unstable on this platform.
