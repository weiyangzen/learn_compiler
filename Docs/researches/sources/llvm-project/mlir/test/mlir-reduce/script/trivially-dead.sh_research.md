# Research: sources/llvm-project/mlir/test/mlir-reduce/script/trivially-dead.sh

## Purpose
Implements a tiny interestingness predicate for the presence of `arith.constant 2 : i32`.

## Important APIs/Data Structures
Uses shell negation around `cat | grep`; grep success yields script failure, making the case interesting.

## Control Flow
The comment typo `arith.constat` is nonfunctional but can confuse readers.

## Dependencies
Depends on POSIX `/bin/sh` and, for nontrivial scripts, `mlir-opt`, `grep`, `cat`, and temporary-file support.

## Integration Points
Called by `mlir-reduce` tests as external interestingness scripts where exit code 1 means interesting and 0 means uninteresting.

## Risks
Shell exit-code polarity is intentionally opposite of normal success semantics; changes can invert reducer behavior.

## Test/Build Signals
Validation is through mlir-reduce lit tests that invoke the script and observe reduction behavior.

Source length: 4 lines.
