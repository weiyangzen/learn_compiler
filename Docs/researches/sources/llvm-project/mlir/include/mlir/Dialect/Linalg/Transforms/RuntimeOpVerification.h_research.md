# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/Transforms/RuntimeOpVerification.h

## Purpose
This header declares registration for Linalg external models of runtime-verifiable operation interfaces.

## Important APIs/Data Structures
The public API is `mlir::linalg::registerRuntimeVerifiableOpInterfaceExternalModels(DialectRegistry &registry)`. `DialectRegistry` is forward-declared.

## Control Flow
Clients call the registration function during dialect setup. The implementation registers external models that can emit or participate in runtime verification for Linalg operations.

## Dependencies
The header depends on MLIR dialect registry infrastructure and implementation-side runtime verification interfaces. It deliberately avoids including concrete interface headers.

## Integration Points
This hook lets Linalg ops participate in runtime verification passes or transforms that insert dynamic checks. It may be pulled into the aggregate interface registration path.

## Risks
If not registered, runtime verification may skip Linalg-specific invariants. If models emit overly strong checks, valid dynamic programs may fail; if too weak, invalid shape/indexing cases may reach lowerings.

## Test/Build Signals
Compilation verifies the declaration. Runtime verification tests should register the models and check that representative Linalg ops get expected dynamic assertions or verification behavior.
