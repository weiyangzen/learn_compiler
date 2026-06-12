# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/IR/AMDGPUDialect.cpp

## Purpose
Initializes the AMDGPU dialect, registers operations, types, attributes, inlining behavior, and promised external memref interfaces.

## Important APIs/data structures
`AMDGPUDialect::initialize` is the main API. `AMDGPUInlinerInterface` permits inlining for AMDGPU operations. The dialect declares promised `memref::IndexedAccessOpInterface` and `memref::IndexedMemCopyOpInterface` implementations for specific AMDGPU ops.

## Control Flow
Initialization adds generated operations, registers types and attributes, attaches the inliner interface, and declares promised interfaces that are later supplied by transform-side external model registration.

## Dependencies
Depends on AMDGPU, Arith, GPU, ROCDL, MemRef memory access interfaces, dialect implementation, builtin types, and inlining utilities.

## Integration Points
The promised interfaces connect this IR dialect to `MemoryAccessOpInterfacesImpl.cpp`, allowing memref alias/index manipulation passes to operate on AMDGPU operations.

## Risks
Promised interfaces must be fulfilled when clients need them; otherwise interface queries can fail at runtime. The inliner currently allows all AMDGPU operations, so any operation with hidden non-inlineable semantics would need special handling.

## Test/build signals
Build uses generated `AMDGPUDialect.cpp.inc` and `AMDGPU.cpp.inc`. Tests should cover dialect registration, operation parsing, inlining legality, and promised interface attachment when external models are registered.
