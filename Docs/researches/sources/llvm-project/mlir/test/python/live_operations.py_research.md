# Research: sources/llvm-project/mlir/test/python/live_operations.py

## Purpose
This test stresses lifetime management for detached operations/modules created from Python, ensuring live operation tracking does not crash when many detached modules are created and discarded.

## Important APIs/Data Structures
Key APIs are `Context`, `Location.unknown`, `Module.create`, generic `Operation.create`, insertion into module bodies, and Python references to detached operations/modules.

## Control Flow
`createDetachedModule` creates a context, location, module, and detached operation pattern. `createManyDetachedModules` repeatedly creates many such modules to stress allocation and finalization paths. The script succeeds by completing without assertions or crashes.

## Dependencies
It imports `mlir.ir`. It depends on the Python binding's live-operation bookkeeping and MLIR operation ownership rules.

## Integration Points
Detached operations are used by builders and transformations before insertion into parent IR. This file complements operation lifecycle tests by stressing repeated creation.

## Risks
Dangling operation wrappers, context destruction while operations are live, and incorrect transfer of detached operation ownership are the main failure modes.

## Test/Build Signals
The lit directive is `# RUN: %PYTHON %s`; no FileCheck is used. A zero exit status is the regression signal.
