# Research: sources/llvm-project/mlir/lib/Conversion/MPIToLLVM/MPIToLLVM.cpp

## Purpose
This file lowers MLIR MPI dialect operations to LLVM dialect calls against an MPI runtime ABI. It converts `!mpi.comm` to an intermediate integer representation, emits or reuses external `MPI_*` function declarations, and maps MPI constants/types differently for MPICH-compatible and OpenMPI implementations.

## Important APIs/data structures
`MPIImplTraits` is the key abstraction. `MPICHImplTraits` returns integer constants for communicators, datatypes, reduction ops, `MPI_STATUS_IGNORE`, and `MPI_IN_PLACE`; `OMPIImplTraits` emits external opaque globals and pointer values for OpenMPI ABI entities. `getOrDefineGlobal` and `getOrDefineFunction` centralize module-level symbol creation. `getRawPtrAndSize` extracts the data pointer, offset, and total element count from a lowered memref descriptor. The conversion entry points are `mpi::populateMPIToLLVMConversionPatterns` and `mpi::registerConvertMPIToLLVMInterface`.

## Control flow
Each op-specific `ConvertOpToLLVMPattern` converts operands through the `LLVMTypeConverter`, fetches the surrounding `ModuleOp`, selects ABI traits via `MPIImplTraits::get`, constructs the runtime declaration type, emits a `LLVM::CallOp`, and replaces or erases the MPI op depending on whether the optional return value is used. Communicator rank, size, and split allocate stack storage for out parameters and load the result. Point-to-point and collective operations compute buffer pointers and counts from memrefs. `AllGather` and `ReduceScatterBlock` derive per-rank counts with `createOrFoldCommSize`, which may fold `MPI:comm_world_size` from DLTI.

## Dependencies
The file depends on ConvertToLLVM interfaces, LLVM common conversion patterns, Arith, ControlFlow, DLTI, LLVM dialect/types, MPI dialect and MPI utilities, and dialect conversion. DLTI provides the `MPI:Implementation` and `MPI:comm_world_size` hooks; LLVM dialect provides calls, globals, alloca/load, casts, constants, GEP, arithmetic, and assertions.

## Integration points
The registered `ConvertToLLVMPatternInterface` lets the MPI dialect contribute its lowering patterns to broader convert-to-LLVM pipelines. Runtime integration is through emitted external declarations such as `MPI_Init`, `MPI_Finalize`, `MPI_Comm_rank`, `MPI_Send`, `MPI_Recv`, `MPI_Allgather`, `MPI_Allreduce`, and `MPI_Reduce_scatter_block`. Module DLTI controls whether MPICH or OpenMPI ABI encodings are emitted.

## Risks
The MPICH path hard-codes ABI constants, so mismatched MPI implementations can silently produce wrong runtime values. The OpenMPI path assumes specific external symbol names and opaque struct conventions. `getRawPtrAndSize` truncates dimensions to i32 and multiplies counts as i32, so large buffers may overflow MPI count width. Unsupported element types assert rather than fail gracefully. Collective in-place detection compares adapted buffer values directly, which may miss semantic aliasing after casts. `CommSplitOpLowering` loads the new communicator as i32 before sign-extending to i64, which is tailored to MPICH-like integer communicators and is riskier for pointer-sized communicators.

## Test/build signals
Tests should cover both default/MPICH and `MPI:Implementation = "OpenMPI"` DLTI paths, declaration reuse, datatype and reduction-op mappings, optional retval replacement, folded communicator size, all collective signatures, and diagnostics for unknown implementation strings. Build success requires LLVM common conversion, DLTI, control-flow, LLVM dialect, and MPI dialect links.
