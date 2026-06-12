# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCLegalizeSerial.cpp

## Purpose
Rewrites `acc.serial` into an equivalent `acc.parallel` with `num_gangs(1)`, `num_workers(1)`, and `vector_length(1)` so later passes can handle a unified parallel representation.

## Important APIs/data structures
The key pattern is `ACCSerialOpConversion`, applied by the `ACCLegalizeSerial` function pass. It uses `arith::ConstantIntOp`, `acc::ParallelOp::create`, OpenACC device type attributes, dense segment attributes, and greedy pattern rewriting.

## Control Flow
The rewrite creates a constant `1`, builds segment and device-type attributes, constructs a parallel op by copying most serial operands and attributes while supplying the single-gang/worker/vector operands, moves the serial region body into the parallel op, and replaces the serial op.

## Dependencies
Depends on Arith, Func, OpenACC dialect, MLIR pattern rewriting, and greedy rewrite driver.

## Integration Points
Often used before lowering paths that only handle `acc.parallel` dimensions. It preserves data, private, firstprivate, reduction, async/wait, default, and combined attributes.

## Risks
The same `numValues` vector is reused for gang, worker, and vector operands, so segment attributes must align with `ParallelOp` expectations. Region body transfer assumes no extra adaptation is needed beyond op replacement.

## Test/build signals
Tests should verify operand/attribute preservation, region movement, generated constants, device type `none`, and removal of `acc.serial`. Build coverage is through `MLIROpenACCTransforms`.
