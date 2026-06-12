# Research: sources/llvm-project/mlir/include/mlir/Dialect/Ptr/IR/PtrOps.td

## Purpose
Defines the TableGen operation surface for the MLIR `ptr` dialect. The file models pointer constants, casts between raw `!ptr.ptr` and ptr-like types, metadata extraction, scalar/vector memory operations, pointer arithmetic, pointer difference, storage, and target-dependent type offsets.

## Important APIs/Data Structures
Key generated ops are `ptr.constant`, `ptr.from_ptr`, `ptr.to_ptr`, `ptr.get_metadata`, `ptr.load`, `ptr.store`, `ptr.masked_load`, `ptr.masked_store`, `ptr.gather`, `ptr.scatter`, `ptr.ptr_add`, `ptr.ptr_diff`, and `ptr.type_offset`. Shared constraints include `AlignmentProp`, ptr-like/int-like type predicates, 1-D mask/value/pointer shaped types, atomic ordering properties, memory effect interfaces, and `ViewLikeOpInterface` for pointer addition.

## Control Flow
The file is declarative TableGen. Runtime control flow is encoded as operation semantics: loads/stores and gather/scatter perform memory access; masked variants gate lanes by `i1` masks; casts are pure and verifier-checked; `ptr_add` infers result types; `ptr_diff` computes an integer byte-distance shaped like operands.

## Dependencies
Includes pointer dialect, pointer attributes, enums, memory-space interfaces, type inference, side effects, view-like interfaces, and op assembly interfaces.

## Integration Points
Generated operation classes are consumed by the ptr dialect implementation, parsers/printers, verifiers, folders, builders, memory-effect modeling, and lowerings that map ptr semantics to target memory operations.

## Risks
Atomic operations require explicit alignment and legal value types; shaped pointer operations require exact shape/container compatibility; memory-space mismatches in casts are invalid; flag semantics such as `nuw`, `nsw`, or `nusw` may introduce poison-like behavior if lowerings mis-handle overflow.

## Test/Build Signals
Build signals are TableGen generation of ptr op declarations and C++ compilation of generated interfaces. Useful tests should cover parsing/printing, verifier failures for mismatched shapes and memory spaces, atomic alignment checks, folding of casts/constants, and memory-effect classification.
