# Research: sources/llvm-project/mlir/include/mlir-c/Support.h

## Purpose
This header defines shared support types and helpers used across MLIR C APIs, including export annotations, string references, logical results, LLVM thread pool and raw stream wrappers, and TypeID utilities.

## Important APIs/Data Structures
- `MLIR_CAPI_EXPORTED` and `MLIR_PYTHON_API_EXPORTED` control symbol visibility.
- `MlirStringRef` is a non-owning sized string view with constructors and equality.
- `MlirStringCallback` is the standard chunked string emission callback.
- `MlirLogicalResult` wraps success/failure with explicit helper constructors and predicates.
- Opaque handles wrap LLVM thread pools, raw file streams, `MlirTypeID`, and `MlirTypeIDAllocator`.

## Control Flow
Clients create string refs for API calls, receive output through callbacks, inspect logical results, create/destroy thread pools or file streams, and allocate or compare type IDs.

## Dependencies
It uses only standard C headers for booleans, size, and integer types.

## Integration Points
Nearly every MLIR C API header includes this file directly or indirectly. It standardizes ABI-visible helpers for diagnostics, printing, pass pipelines, type IDs, and file output.

## Risks
`MlirStringRef` does not own memory and need not be null-terminated, so caller storage must outlive the call. `mlirTypeIDCreate` requires a unique 8-byte-aligned pointer valid for the type ID lifetime. Allocated TypeIDs die with their allocator.

## Test/Build Signals
Tests should cover symbol visibility builds, string ref equality, logical result predicates, thread pool lifecycle, raw file stream error callbacks, and TypeID allocator lifetime.
