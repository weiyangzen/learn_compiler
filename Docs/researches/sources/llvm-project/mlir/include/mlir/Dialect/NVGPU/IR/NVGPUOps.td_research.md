# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/IR/NVGPUOps.td

## Purpose
Defines NVGPU dialect operations that model NVIDIA GPU-specific memory, synchronization, and matrix instructions at a level between GPU/Vector dialects and NVVM/PTX.

## Important APIs/data structures
Major operation families are `nvgpu.ldmatrix`, `nvgpu.mma.sync`, `nvgpu.mma.sp.sync`, `nvgpu.device_async_copy/create_group/wait`, `nvgpu.mbarrier.*`, TMA descriptor/load/store/prefetch/fence/create operations, warpgroup descriptor/MMA/store/init operations, and `nvgpu.rcp`.

## Control flow
The file is declarative. Operational sequencing is encoded in SSA tokens and barriers: async copies produce tokens grouped and waited on; mbarrier ops create, initialize, arrive, and wait; WGMMA operations model asynchronous groups through op semantics and lowering.

## Dependencies
Includes NVVM enum definitions, NVGPU dialect definitions, and NVGPU type definitions. It uses MLIR traits for memory effects, purity, same element types, operand segment sizing, and verifiers.

## Integration points
Ops lower to NVVM/PTX operations and are generated from vector, linalg, and GPU transformations. Some ops promise MemRef memory access interfaces through external models, enabling alias folding and shared-memory optimization.

## Risks
The ops encode PTX-specific constraints for vector shapes, matrix fragments, TMA descriptors, shared memory, mbarrier use, predicates, and async ordering. Incorrect verifier constraints or lowering mappings can produce invalid PTX or race-prone synchronization.

## Test/build signals
Signals include TableGen generation, parser/printer tests, verifier tests for matrix/TMA/barrier constraints, conversion tests to NVVM, and transform tests that rewrite vector/linalg operations into these ops.
