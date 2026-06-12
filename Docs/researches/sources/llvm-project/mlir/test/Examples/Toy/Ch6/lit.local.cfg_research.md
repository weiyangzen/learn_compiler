# Research: sources/llvm-project/mlir/test/Examples/Toy/Ch6/lit.local.cfg

## Purpose
This lit config gates Toy chapter 6 tests on host JIT support.

## Important APIs/Data Structures
It inspects `config.available_features` for `host-supports-jit` and sets `config.unsupported`.

## Control Flow
If `host-supports-jit` is absent, all tests in the directory are marked unsupported.

## Dependencies
It depends on MLIR lit site configuration adding the `host-supports-jit` feature when native JIT execution is available.

## Integration Points
This protects Toy chapter 6 execution tests, which require native execution-engine support.

## Risks
Incorrect feature detection can skip valid tests or run JIT tests on unsupported hosts.

## Test/Build Signals
Lit should only run the directory when `host-supports-jit` is present.
