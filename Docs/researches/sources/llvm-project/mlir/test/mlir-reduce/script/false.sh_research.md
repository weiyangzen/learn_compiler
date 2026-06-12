# Research: sources/llvm-project/mlir/test/mlir-reduce/script/false.sh

## Purpose
Provides an always-uninteresting reducer oracle.

## Important APIs/Data Structures
A simple shell script that exits 0.

## Control Flow
Used when tests need an oracle that never preserves a candidate.

## Dependencies
Depends on POSIX `/bin/sh` and, for nontrivial scripts, `mlir-opt`, `grep`, `cat`, and temporary-file support.

## Integration Points
Called by `mlir-reduce` tests as external interestingness scripts where exit code 1 means interesting and 0 means uninteresting.

## Risks
Shell exit-code polarity is intentionally opposite of normal success semantics; changes can invert reducer behavior.

## Test/Build Signals
Validation is through mlir-reduce lit tests that invoke the script and observe reduction behavior.

Source length: 6 lines.
