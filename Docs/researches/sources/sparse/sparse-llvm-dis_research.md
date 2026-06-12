# Research: sources/sparse/sparse-llvm-dis

## Purpose
`sparse-llvm-dis` is a shell helper for testing LLVM bitcode emitted by `sparse-llvm`. It runs the compiler, disassembles the bitcode, and removes target lines for more stable output.

## Important APIs/Data Structures
There are no C data structures. The script uses `LLVM_CONFIG` or `llvm-config` to find `llvm-dis`, computes its own directory with `dirname`, and forwards all arguments to `sparse-llvm`.

## Control Flow
The script exits with an error message if called without input files. Otherwise it pipes `$DIRNAME/sparse-llvm "$@"` into `llvm-dis`, then filters out lines beginning with `target ` via `grep -v`.

## Dependencies
It depends on POSIX `sh`, `llvm-config`, `llvm-dis`, `grep`, and the adjacent `sparse-llvm` binary.

## Integration Points
This is a test-facing wrapper around the LLVM backend. It is useful in expected-output tests that should not depend on host target triple or data layout lines.

## Risks
The script uses `set +e`, so pipeline failures may not stop execution consistently across shells unless callers inspect pipeline status. Filtering all `target` lines hides target-related backend regressions.

## Test/Build Signals
A useful signal is `sparse-llvm-dis input.c` producing readable LLVM IR without `target` header lines. Missing LLVM tools or an unbuilt `sparse-llvm` fail before compiler behavior is tested.
