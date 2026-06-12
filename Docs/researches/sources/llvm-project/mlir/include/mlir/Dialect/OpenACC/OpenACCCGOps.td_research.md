# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCCGOps.td

## Purpose
`OpenACCCGOps.td` defines intermediate OpenACC dialect operations used during decomposition and lowering, rather than direct source-level OpenACC constructs. It is included from `OpenACCOps.td` after the core dialect, type, attribute, and interface definitions are available. Its operations bridge high-level `acc.parallel`/`acc.kernels`/`acc.serial` constructs toward GPU execution, privatization, and reduction code generation.

## Important APIs/Data Structures
- `acc.reduction_init`, `acc.reduction_combine_region`, and `acc.reduction_combine` materialize reduction recipe initialization and combination. They use `OpenACC_AnyPointerOrMappableType`, `OpenACC_ReductionOperatorAttr`, `YieldOp`, and `RegionBranchOpInterface`.
- `acc.kernel_environment` wraps decomposed data mapping, `async`, and `wait` behavior around a compute region. It carries variadic data operands, segmented wait operands, device-type arrays, and `MemoryEffects` on `OpenACC_ConstructResource` and `OpenACC_CurrentDeviceIdResource`.
- `acc.firstprivate_map` is a `DataEntryOp` specialization for firstprivate initial mapping without present-counter behavior.
- `acc.privatize` produces `!acc.private_type<T>` handles, optionally parameterized by dynamic sizes and GPU parallel dimensions.
- `acc.private_local` materializes the underlying current-context storage from a privatized handle.
- `acc.par_width` produces launch-width values associated with `GPUParallelDimAttr`.
- `acc.compute_region` is an isolated offload region with launch operands, captured input operands, optional GPU async stream, origin metadata, and optional kernel/module symbol names.

## Control Flow
Reduction init/combine-region ops execute single-block regions with implicit `acc.yield` terminators and expose region-branch behavior for analysis. `acc.kernel_environment` owns a single no-terminator region used to host decomposed compute code. `acc.compute_region` is `IsolatedFromAbove`; launch operands are threaded first to body block arguments, then `ins` captures are threaded after them, and its terminator is an `acc.yield`.

## Dependencies
The file depends on definitions supplied by `OpenACCOps.td`, including `OpenACC_Op`, data-entry base classes, attributes, types, `YieldOp`, and GPU parallel dimension attributes. It includes `InferTypeOpInterface.td` and relies on MLIR interfaces such as memory effects, region branching, and GPU async token type recognition.

## Integration Points
Decomposition passes can create `KernelEnvironmentOp::createAndPopulate` from compute constructs. GPU lowering consumes `acc.compute_region`, `acc.par_width`, kernel symbol attributes, and stream operands. Privatization/reduction lowering consumes `acc.privatize`, `acc.private_local`, and the reduction materialization ops after recipe expansion.

## Risks
The launch and input argument ordering in `acc.compute_region` is a fragile contract for parsers, verifiers, canonicalizers, and GPU lowering. Reduction ops must keep recipe result types and pointer/mappable semantics aligned or later memory-effect and atomic lowering can miscompile. `acc.private_local` permits a result surface type that may differ from the private handle base type, so consumers must treat layout aliasing carefully.

## Test/Build Signals
TableGen generation should produce C++ op declarations and parsers/printers for these ops through the normal OpenACC dialect targets. Useful tests are MLIR parser/verifier tests for reduction regions, `kernel_environment` async/wait syntax, `compute_region` custom assembly, canonicalization of duplicate/unused `ins`, and GPU lowering tests that prove launch dimensions and captures survive decomposition.
