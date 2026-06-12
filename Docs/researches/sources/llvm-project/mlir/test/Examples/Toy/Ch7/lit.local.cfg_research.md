# Research: sources/llvm-project/mlir/test/Examples/Toy/Ch7/lit.local.cfg

## Purpose
This lit config gates Toy chapter 7 tests on host JIT support.

## Important APIs/Data Structures
It uses `config.available_features` and assigns `config.unsupported`.

## Control Flow
When `host-supports-jit` is not in the available feature set, lit marks the directory unsupported.

## Dependencies
It depends on the MLIR lit configuration exposing JIT support as an available feature.

## Integration Points
Toy chapter 7 depends on execution-engine behavior; this local config avoids running those tests where JIT is unavailable.

## Risks
Feature drift in lit configuration would directly affect test scheduling.

## Test/Build Signals
Tests in the directory run only when the `host-supports-jit` feature is active.
