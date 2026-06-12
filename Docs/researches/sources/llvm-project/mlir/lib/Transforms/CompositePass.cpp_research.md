# Research: sources/llvm-project/mlir/lib/Transforms/CompositePass.cpp

## Purpose
This file implements a composite fixed-point pass that repeatedly runs a nested pass pipeline until the operation fingerprint stops changing or a maximum iteration count is reached.

## Important APIs/data structures
`CompositeFixedPointPass` derives from generated `impl::CompositeFixedPointPassBase`. It owns a dynamic `OpPassManager` and uses `OperationFingerPrint` for convergence detection. The factory is `createCompositeFixedPointPass(std::string, function_ref<void(OpPassManager &)>, int)`.

## Control Flow
The factory constructor populates a dynamic pass manager, serializes its textual pipeline, and stores the requested name and iteration limit. `initializeOptions` reparses the stored textual pipeline into the dynamic pass manager after option parsing. `initialize` rejects non-positive iteration limits. `runOnOperation` fingerprints the operation, runs the nested pipeline repeatedly, warns on non-convergence after the maximum iterations, and exits once a new fingerprint equals the prior one.

## Dependencies
It depends on pass infrastructure, pass manager support, generated pass declarations, textual pass pipeline parsing, and operation fingerprinting.

## Integration Points
Clients use the factory to package a custom pipeline under a named pass. Dependent dialects are forwarded from the dynamic pass manager to the outer pass manager.

## Risks
Fingerprint equality is structural and may miss semantic convergence questions outside printed IR state. The iteration check increments after running, so exact max-iteration behavior should be tested carefully. Pipeline serialization and reparsing must preserve pass options for dynamically created pipelines.

## Test/build signals
Tests should cover fixed-point convergence, non-convergence warning, invalid `maxIter`, nested pipeline failure, dependent dialect forwarding, and textual pipeline option round-tripping.
