# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCComputeLowering.cpp

## Purpose

`ACCComputeLowering.cpp` implements the `acc-compute-lowering` transform. The pass decomposes source-level OpenACC compute constructs into codegen-oriented operations by replacing `acc.parallel`, `acc.kernels`, and `acc.serial` with an `acc.kernel_environment` containing an `acc.compute_region`. It also lowers `acc.loop` operations to SCF loops while the original compute context is still available.

The resulting IR separates data-environment handling from compute-body execution, threads live-ins explicitly through compute-region inputs, and records known gang/worker/vector launch information as `acc.par_width` operands and `par_dims` attributes.

## Important APIs/data structures

`ACCComputeLowering` derives from the generated `acc::impl::ACCComputeLoweringBase<ACCComputeLowering>` and uses the generated `deviceType` pass option.

Helper functions include `stripIndexCasts`, `isGangWorkerVectorAllOne`, `isEffectivelySerial`, `isOpInComputeRegion`, `isOpInSerialRegion`, `setParDimsAttr`, `materializeConstantLiveInsIntoRegion`, `insertParDim`, `getParallelDimensions`, and `assignKnownLaunchArgs`.

`ACCLoopConversion` rewrites `acc.loop` operations. It uses utility functions from `OpenACCUtilsLoop.h` to convert unstructured loops to `scf.execute_region`, structured loops to `scf.parallel`, or structured loops to `scf.for`. It uses `LoopParMode`, loop gang/worker/vector attributes, routine specialization metadata, and a `DefaultACCToGPUMappingPolicy` to choose sequential or GPU parallel dimensions.

`ComputeOpConversion<ComputeConstructT>` rewrites `ParallelOp`, `KernelsOp`, and `SerialOp`. It creates a `KernelEnvironmentOp`, emits launch `ParWidthOp` values, collects live-ins with `getUsedValuesDefinedAbove`, clones constant live-ins into the region, and calls `buildComputeRegion` to move the original compute body into an `acc.compute_region`.

The pass uses `SetVector<Value>` for stable live-in collection, `IRMapping` for region movement, `GPUParallelDimAttr` and `GPUParallelDimsAttr` for parallelism annotations, and `ACCToGPUMappingPolicy` for mapping OpenACC gang/worker/vector levels to GPU processor dimensions.

## Control Flow

`runOnOperation()` executes in two greedy rewrite phases. The first phase applies only `ACCLoopConversion`, so loops are converted while their original enclosing `acc.parallel`, `acc.kernels`, `acc.serial`, `acc.compute_region`, or specialized routine context can still be queried. The second phase applies compute construct conversions to replace top-level compute constructs with kernel environment plus compute region structure.

Loop conversion starts by handling unstructured loops, which become `scf.execute_region`. For structured loops, it reads the default-or-device-type parallelism mode. Explicit `seq`, any enclosing serial/effectively-serial region, or a specialized routine at `ParLevel::seq` becomes `scf.parallel` annotated with sequential `par_dims`. `auto` loops in non-serial compute regions become `scf.for` with collapse enabled so later analysis can decide parallelization. Orphan loops outside compute constructs and non-specialized routines become sequential `scf.for` with collapse disabled. Independent loops become `scf.parallel`, and gang/worker/vector clauses are mapped to GPU dimensions if present.

Launch argument assignment handles `acc.serial` as a single sequential `acc.par_width`. For `acc.parallel` and `acc.kernels`, if all gang, worker, and vector widths are constant one, it also emits a single sequential width. Otherwise, it emits `acc.par_width` operations for device-specific or default `num_gangs`, `num_workers`, and `vector_length` operands, casting values to index-like type as needed and mapping gang dimensions by ordinal.

Compute construct conversion creates the kernel environment first and moves insertion into it. It then collects values used inside the original compute region but defined above it. Constant defining ops are cloned into the region and removed from the live-in list, reducing compute-region inputs. Finally, `buildComputeRegion` creates the codegen region with launch args, live-in inputs, the original operation name, the original region, and an IR mapping. If region construction fails, the newly created kernel environment is erased and the rewrite fails.

## Dependencies

The file depends on generated OpenACC pass definitions, OpenACC dialect APIs, OpenACC parallel mapping, OpenACC utility headers, loop conversion utilities, SCF conversion helpers exposed through OpenACC utils, arith constants/casts, function interfaces, greedy pattern rewriting, region live-in utilities, and LLVM STL helpers.

It assumes `KernelEnvironmentOp::createAndPopulate`, `ParWidthOp`, `ComputeRegionOp`, `buildComputeRegion`, `LoopOp` parallelism query methods, and `GPUParallelDimsAttr` behavior from the OpenACC IR implementation are available and semantically aligned.

## Integration Points

This pass is a bridge from source-level OpenACC operations to later codegen passes. Downstream passes can operate on `acc.compute_region` without reinterpreting `acc.parallel`, `acc.kernels`, or `acc.serial` clauses, and can inspect launch widths and SCF loop `par_dims` to assign GPU execution.

It integrates with routine specialization by treating specialized seq routines as serial contexts for loop conversion. It also integrates with live-in canonicalization by explicitly wiring non-constant external values through compute-region inputs and leaving constants cloned inside the region.

The pass depends on canonicalization from `OpenACCCG.cpp` to simplify duplicate or unused compute-region inputs after conversion. It also feeds later privatization and GPU mapping passes by preserving original compute op names in `buildComputeRegion` and assigning deterministic GPU parallel dimensions.

## Risks

The two-phase order is essential. If compute constructs are converted before loops, `isOpInSerialRegion` and loop parallelism decisions can lose the source-level context needed to choose between `scf.for`, sequential `scf.parallel`, and parallel `scf.parallel`.

Effective-serial detection only recognizes explicit constant-one gang/worker/vector operands after stripping `arith.index_cast`. Missing operands, dynamic values, or equivalent constants expressed through other operations do not count as serial.

Loop conversion changes semantics encoded in `acc.loop` into SCF structure plus attributes. Incorrect classification of orphan, auto, independent, serial, or specialized-routine loops could expose loops to later auto-parallelization incorrectly or suppress intended parallel execution.

Live-in handling clones only constant-like defining ops. Other values are threaded through compute-region inputs, so region argument ordering and operand mapping must stay consistent with `ComputeRegionOp` verification. Constants with side effects would be unsafe to clone, but the code relies on MLIR's constant-like matching to avoid that.

Launch argument mapping assumes gang dimension ordinals map cleanly through `getGangParLevel` and the selected `ACCToGPUMappingPolicy`. Changes to OpenACC gang semantics or GPU mapping policy can affect downstream launch shape.

## Test/build signals

Tests should check lowering of `acc.serial`, effectively serial `acc.parallel` and `acc.kernels`, and non-serial compute constructs into `acc.kernel_environment` plus `acc.compute_region` with the expected `acc.par_width` launch operands.

Loop tests should cover unstructured loops, explicit `seq`, inferred serial contexts, `auto` loops, orphan loops, independent loops with gang/worker/vector clauses, collapse behavior, and specialized seq routines. FileCheck should verify whether the result is `scf.execute_region`, `scf.for`, or `scf.parallel`, and whether `par_dims` is sequential or mapped to expected GPU dimensions.

Live-in tests should verify constants are cloned into the compute region while non-constant external values become `ins` operands. Additional tests should cover device-type-specific launch operands, fallback to default device type, index casts for launch widths, and failure cleanup if compute-region construction cannot be performed.

Build failures are likely if OpenACC utility function names, generated pass options, `LoopOp` accessors, `KernelEnvironmentOp::createAndPopulate`, `ParWidthOp`, `ComputeRegionOp`, or GPU parallel attribute APIs change.
