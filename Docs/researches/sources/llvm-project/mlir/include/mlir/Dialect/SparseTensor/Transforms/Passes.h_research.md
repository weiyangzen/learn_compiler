# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/Transforms/Passes.h

## Purpose
This header declares SparseTensor transform pass entry points, option enums, pattern population helpers, type converters, and pass registration hooks. It is the C++ API for constructing and composing sparse tensor lowering passes.

## Important APIs and Data Structures
Top-level enums define `SparseParallelizationStrategy`, `ReinterpretMapScope`, and `SparseEmitStrategy`. In `mlir::sparse_tensor`, `LoopOrderingStrategy` controls loop ordering preferences during sparse code generation.

Generated pass declarations are included with `GEN_PASS_DECL`. Manual APIs include pattern population and pass constructors for sparse assembler, reinterpret map, pre-sparsification rewrite, sparsification, stage sparse operations, lower-to-foreach, lower-foreach-to-SCF, lower sparse iteration to SCF, runtime conversion, direct sparse tensor codegen, sparse buffer rewrite, vectorization, GPU codegen/libgen, storage specifier to LLVM, sparsification-and-bufferization, and sparse space collapse.

Important data structures include `SparsificationOptions`, `SparseIterationTypeConverter`, `SparseTensorTypeToPtrConverter`, `SparseTensorTypeToBufferConverter`, and `StorageSpecifierToLLVMTypeConverter`.

## Control Flow
Clients either create whole passes or populate rewrite patterns into an existing pattern set. The pass family reflects the sparse lowering flow: prepare ABI or maps, sparsify linalg, stage complex sparse ops, lower high-level sparse ops to foreach/iterator constructs or SCF, convert sparse tensor types to runtime pointers or concrete buffers, rewrite buffers, vectorize/GPU-lower, and finally lower storage specifiers.

## Dependencies
The header includes one-shot bufferization analysis declarations, pattern matching, pass infrastructure, and dialect conversion. It includes generated pass declarations from `Passes.h.inc`, which are produced from `Passes.td`.

## Integration Points
This is consumed by the sparse tensor pipeline header, standalone tools, pass registration code, and tests that instantiate individual passes. The type converters integrate sparse tensor types with MLIR dialect conversion infrastructure.

## Risks
Pass option enums must remain synchronized with `Passes.td` and pipeline options. Runtime-library and direct-codegen paths have different legality and deallocation behavior, so callers must choose compatible pass sequences. External users may depend on constructor overloads and option defaults, making API churn visible.

## Test and Build Signals
Build signals include successful TableGen generation of `Passes.h.inc` and compilation of all declarations against pass implementations. Tests should cover individual pass creation, pattern population paths, runtime-library and direct-codegen conversion paths, vector/GPU options, and complete sparse tensor pipeline composition.
