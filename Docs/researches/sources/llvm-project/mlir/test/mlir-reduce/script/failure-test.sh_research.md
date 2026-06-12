# Research: sources/llvm-project/mlir/test/mlir-reduce/script/failure-test.sh

## Purpose
Runs `mlir-opt` with `-test-mlir-reducer` and treats a stderr failure match as an interesting reducer case.

## Important APIs/Data Structures
Temporary stdout/stderr files, exit-status test, and `grep 'failure'` over stderr.

## Control Flow
It returns 1 only when the optimizer fails and emits the expected word; all other outcomes are uninteresting.

## Dependencies
Depends on POSIX `/bin/sh` and, for nontrivial scripts, `mlir-opt`, `grep`, `cat`, and temporary-file support.

## Integration Points
Called by `mlir-reduce` tests as external interestingness scripts where exit code 1 means interesting and 0 means uninteresting.

## Risks
Shell exit-code polarity is intentionally opposite of normal success semantics; changes can invert reducer behavior.

## Test/Build Signals
Validation is through mlir-reduce lit tests that invoke the script and observe reduction behavior.

Source length: 16 lines.
