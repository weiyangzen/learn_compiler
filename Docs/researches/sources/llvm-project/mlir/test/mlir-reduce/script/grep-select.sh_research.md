# Research: sources/llvm-project/mlir/test/mlir-reduce/script/grep-select.sh

## Purpose
Implements an interestingness oracle for the documentation example by searching optimizer output for `arith.select`.

## Important APIs/Data Structures
Runs `mlir-opt`, pipes combined output to grep, and exits 1 when the pattern is present.

## Control Flow
Used by `mlir-reduce` tests that reduce while preserving an `arith.select` signal.

## Dependencies
Depends on POSIX `/bin/sh` and, for nontrivial scripts, `mlir-opt`, `grep`, `cat`, and temporary-file support.

## Integration Points
Called by `mlir-reduce` tests as external interestingness scripts where exit code 1 means interesting and 0 means uninteresting.

## Risks
Shell exit-code polarity is intentionally opposite of normal success semantics; changes can invert reducer behavior.

## Test/Build Signals
Validation is through mlir-reduce lit tests that invoke the script and observe reduction behavior.

Source length: 8 lines.
