# Research: sources/rust/tests/ui/debuginfo/windows_gnu_split_debuginfo_packed.rs

## Purpose
This UI test verifies that `-Csplit-debuginfo=packed` is rejected as unstable on Windows GNU-family targets.

## Important APIs/Data Structures
The source is a minimal `no_core`/`no_std` crate. The revision list covers aarch64, i686, x86_64, UWP, GNU, and GNU LLVM target variants.

## Control Flow
There is no program flow; each revision compiles the empty crate with the same packed split-debuginfo option and a different target.

## Dependencies
It depends on target LLVM components and rustc's split-debuginfo option validation. The GCC backend is ignored.

## Integration Points
The file ties target specs to codegen option stability checking for packed split debuginfo.

## Risks
If packed split debuginfo becomes stable on these targets, this test must change from an error expectation to pass coverage.

## Test/Build Signals
Expected signal is an error that `-Csplit-debuginfo=packed` is unstable on this platform.
