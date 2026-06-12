# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/IR/OpenACCCG.cpp

## Purpose

`OpenACCCG.cpp` implements OpenACC code-generation-only dialect pieces: operations, attributes, and helper APIs used after source-level OpenACC constructs are decomposed for lowering. These entities are not direct OpenACC language constructs. They model kernel environments, compute regions, launch widths, mapped firstprivate initialization, reduction helper regions, and GPU parallel dimension attributes used by later assignment, privatization, and GPU lowering stages.

The file is deliberately separate from the main dialect implementation because it owns the intermediate representation created by lowering passes such as `ACCComputeLowering`, rather than the primary source-facing OpenACC operations.

## Important APIs/data structures

`KernelEnvironmentOp` models the data/synchronization environment around a lowered compute region. It implements region-branch behavior, has a canonicalization pattern to remove empty environments, and exposes `createAndPopulate` template instantiations for `ParallelOp`, `KernelsOp`, and `SerialOp`.

`ComputeRegionOp` is the central codegen operation. It carries launch operands, input operands, an optional stream operand, a body region, and optional results. Important APIs include `appendInputArg`, `wireHoistedValueThroughIns`, `getLaunchArg`, `getKnownLaunchArg`, `getKnownConstantLaunchArg`, `isEffectivelySerial`, `parDimToWidth`, `getLaunchParDims`, `getOperand(BlockArgument)`, `getBlockArg(Value)`, `gpuParWidth`, custom parse/print methods, verifier, and canonicalization patterns for duplicate and unused input args.

`ParWidthOp` is assumed by `ComputeRegionOp` launch arguments; launch operands must be results of `acc.par_width`. The file uses `GPUParallelDimAttr` to identify sequential, thread, and block dimensions.

`GPUParallelDimAttr` maps MLIR GPU processors to ordered OpenACC parallel dimensions. It provides constructors for sequential, `thread{X,Y,Z}`, and `block{X,Y,Z}` dimensions, parse/print support using GPU processor names, `getOneHigher`, `getOneLower`, and predicates such as `isSeq`, `isAnyThread`, and `isAnyBlock`.

`GPUParallelDimsAttr` is an array attribute over `GPUParallelDimAttr` values. It provides `seq`, `isSeq`, `isParallel`, `isMultiDim`, `hasAnyBlockLevel`, `hasOnlyBlockLevel`, `hasOnlyThreadYLevel`, `hasOnlyThreadXLevel`, parse, and print methods.

Reduction and firstprivate helper ops include `FirstprivateMapInitialOp`, `ReductionInitOp`, `ReductionCombineRegionOp`, and `ReductionCombineOp`, with verifiers, region-branch behavior, invocation bounds, and memory-effect callbacks.

## Control Flow

Canonicalization first handles simple structural cleanup. `RemoveEmptyKernelEnvironment` erases an empty `acc.kernel_environment`, or replaces it with `acc.wait` if synchronization can be represented by a single default-device wait segment. It refuses to canonicalize when wait operands are device-type-specific, include devnum, or have multiple wait segments.

`ComputeRegionRemoveDuplicateArgs` scans input operands after the launch operand prefix. When two input operands are the same value, it rewrites the dropped region block argument to the kept argument, erases the duplicate block argument and operand, and updates operand segment sizes. `ComputeRegionRemoveUnusedArgs` removes input operands whose region block arguments have no uses and likewise updates segment sizes.

`KernelEnvironmentOp::createAndPopulate` creates a kernel environment by copying data, async, wait, wait segment, wait device-type, wait-devnum, and wait-only metadata from the original compute construct, then creates an empty region block and positions the builder inside it.

`ComputeRegionOp` custom printing emits optional `stream`, `launch`, and `ins` clauses mapping region block arguments to operands, then prints result types, the region, and remaining attributes. Parsing reverses that shape, assigns `index` types to launch region arguments, resolves input argument types from the `ins` type list, ensures a terminator, and writes the three-part operand segment size attribute for launch, input, and stream operands.

Launch-dimension queries walk launch operands, require each to come from `ParWidthOp`, compare the op's `parDim`, and return either the `ParWidthOp` result or the underlying known launch argument. Effective serial detection is true for an explicit sequential launch dimension or when all thread and block dimensions are known constant one.

Parallel dimension attributes convert between `gpu::Processor` enum values and stable integer order. That ordering is reused by helpers and by lowering code that keeps parallel dimensions sorted from higher to lower GPU hierarchy.

## Dependencies

The file depends on `mlir/Dialect/OpenACC/OpenACC.h` for generated op and attr declarations, the GPU dialect for processor enums, static value utilities for constant launch width detection, pattern rewriting and region utilities for canonicalization, control-flow interfaces for region branch behavior, and LLVM STL helpers.

It relies on operation definitions from `OpenACCCG*.td` being consistent with the handwritten parse/print and operand segment logic. It also relies on `ParWidthOp` carrying a `GPUParallelDimAttr` and, optionally, a launch argument value that can be inspected as a constant.

## Integration Points

`ACCComputeLowering.cpp` creates `KernelEnvironmentOp`, `ParWidthOp`, and `ComputeRegionOp` instances. Later OpenACC, GPU, and privatization passes consume `ComputeRegionOp` launch dimensions, input threading, and `par_dims` attributes on converted SCF loops.

Generic MLIR analyses use the region-branch implementations and memory-effect models. The firstprivate and reduction helper operations integrate with OpenACC privatization and reduction materialization by exposing region invocation bounds and effects.

The canonicalization patterns are intended to run during standard canonicalization pipelines and after lowering passes have threaded live-ins through compute regions. Removing duplicate and unused inputs reduces region signatures before further conversion.

GPU dimension attributes integrate OpenACC parallelism with the GPU dialect processor model. This lets lowering policies map OpenACC gang/worker/vector levels onto concrete GPU block/thread dimensions while preserving a compact dialect-specific representation.

## Risks

`ComputeRegionOp` correctness depends on strict alignment between operand order, block argument order, and the operand segment attribute. Any edit that erases or appends operands must update the launch/input/stream segment sizes or the custom parser/printer and verifier will disagree.

The duplicate-argument canonicalizer mutates operands and block arguments in place. It assumes launch arguments are untouched and body argument count initially equals launch plus input operands. A malformed region can trigger assertions before verifier diagnostics.

`RemoveEmptyKernelEnvironment` preserves only a conservative subset of wait semantics. Extending wait forms without updating this canonicalizer could either miss cleanup opportunities or, worse, incorrectly replace a synchronization form with an insufficient `acc.wait`.

`GPUParallelDimAttr` stores processor identity as integer attributes. The helper mappings must stay aligned with `gpu::Processor`; unknown integer values currently map back to sequential in `indexToGpuProcessor`, which can mask malformed attributes if they bypass parser construction.

`ComputeRegionOp::isEffectivelySerial` only detects explicit sequential launch or known constant-one thread/block launch arguments. Dynamic values that are always one at runtime are not detected, and missing dimensions are treated as not proving serial behavior.

## Test/build signals

Strong tests include parser/printer round trips for `acc.compute_region` with launch, input, stream, results, and attributes; verifier failures when launch operands do not come from `acc.par_width`; canonicalization of duplicate and unused input args; empty kernel environment erasure and replacement with `acc.wait`; and refusal to canonicalize multi-segment or device-specific waits.

Additional signals should cover `GPUParallelDimAttr` and `GPUParallelDimsAttr` parsing, printing, ordering, and predicates; `ComputeRegionOp::isEffectivelySerial` for sequential launch and constant-one GPU dimensions; reduction init/combine region yield verification; and memory-effect behavior for firstprivate and reduction helper ops.

Build failures will usually indicate generated codegen op definitions drifting from handwritten parse/print, operand segments, or accessor names. Downstream pass failures often show up as missing `acc.par_width` producers, malformed compute region argument lists, or incorrect `par_dims` interpretation.
