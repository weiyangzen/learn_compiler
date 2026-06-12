# Research: sources/llvm-project/mlir/test/mlir-runner/lit.local.cfg

## Purpose
Gates generic `mlir-runner` tests on sanitizer and host JIT capability, then records native target feature.

## Important APIs/Data Structures
Checks `config.available_features`, `config.root.native_target`, and `config.unsupported`.

## Control Flow
Marks tests unsupported under MSAN or without `host-supports-jit`, then adds `<native-target>-native-target` as a feature.

## Dependencies
Depends on root lit feature probing and native target configuration.

## Integration Points
Controls all JIT-backed mlir-runner tests under this subtree.

## Risks
Host JIT detection is external-tool-dependent; feature naming affects REQUIRES lines.

## Test/Build Signals
Lit feature set contains `host-supports-jit` and the native-target feature when tests are runnable.

Source length: 11 lines.
