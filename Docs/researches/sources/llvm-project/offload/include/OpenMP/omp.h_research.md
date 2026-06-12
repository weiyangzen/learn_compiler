# Research: sources/llvm-project/offload/include/OpenMP/omp.h

## Purpose
This header provides local copies of selected user-facing OpenMP types, constants, and API declarations needed inside the offload implementation.

## Important APIs and Data Structures
It defines `omp_initial_device`, `omp_invalid_device`, `omp_depend_t`, interop properties and return codes, `tgt_foreign_runtime_id_t`, `omp_interop_t`, OpenMP interop query APIs, and `omp_vendor_id_t`.

## Control Flow
There is no implementation control flow. The header exposes declarations with platform-specific calling convention macros for Windows and non-Windows builds.

## Dependencies
It depends only on `<cstdint>` and ABI compatibility with the real OpenMP `omp.h` definitions. A TODO notes that it should include the current build's `omp.h` instead of copying definitions.

## Integration Points
`InteropAPI.h` includes this file to define interop object metadata and public query types. Runtime code can use these declarations without depending directly on generated OpenMP headers.

## Risks
Because definitions are copied, they can diverge from the canonical OpenMP headers. Interop enum values must remain ABI-compatible with OpenMP 5.1 and additional definition documents.

## Test and Build Signals
Builds that include interop support validate type compatibility at compile time. Runtime interop query tests validate the semantics exposed through these declarations.
