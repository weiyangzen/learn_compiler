# Research: sources/llvm-project/mlir/lib/CAPI/Debug/Debug.cpp

## Purpose
This file exposes selected LLVM debug controls through the MLIR C API: enable/disable global debugging, query debug state, set one or more debug types, and test the current debug type.

## Important APIs/data structures
The exported functions are `mlirEnableGlobalDebug`, `mlirIsGlobalDebugEnabled`, `mlirSetGlobalDebugType`, `mlirSetGlobalDebugTypes`, `mlirIsCurrentDebugType`. They wrap LLVM debug globals and utilities including `DebugFlag`, `setCurrentDebugType`, `setCurrentDebugTypes`, and `isCurrentDebugType`. C strings enter as `const char *` arrays.

## Control Flow
`mlirEnableGlobalDebug` assigns `llvm::DebugFlag`; query functions return the current LLVM state. `mlirSetGlobalDebugTypes` builds a `SmallVector<const char *>` from the C array and forwards it to LLVM. There is no ownership transfer for the passed strings.

## Dependencies
Depends on `mlir-c/Debug.h`, `llvm/Support/Debug.h`, and `llvm/ADT/SmallVector.h`. It is built by the `MLIRCAPIDebug` C API library and links `MLIRSupport`.

## Integration Points
C and binding-layer clients use these wrappers to configure debug logging without including LLVM C++ headers. The behavior affects all LLVM debug instrumentation in the process.

## Risks
Debug state is process-global, so tests or embedding applications can interfere with each other. String lifetime is relevant when setting debug types. These APIs should not be treated as thread-local controls.

## Test/build signals
Build should compile `MLIRCAPIDebug`. Test signals are toggling global debug on/off, setting a single type and multiple types, and verifying `mlirIsCurrentDebugType` matches LLVM debug filtering expectations.

