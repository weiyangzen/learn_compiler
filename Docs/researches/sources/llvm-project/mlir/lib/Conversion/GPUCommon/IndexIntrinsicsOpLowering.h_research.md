# Research: sources/llvm-project/mlir/lib/Conversion/GPUCommon/IndexIntrinsicsOpLowering.h

## Purpose
This header declares common lowering support for GPU index-like operations to target-specific LLVM dialect intrinsics, while preserving range metadata and adapting to configured MLIR index bit width.

## Important APIs/data structures
It defines aliases/enums `IndexKind` and `IntrType`, declares `getIndexOpRange`, and provides the templated `gpu::index_lowering::OpLowering<Op, XOp, YOp, ZOp>`. The template maps a source GPU op's `dimension` attribute to target X/Y/Z intrinsic operation classes.

## Control flow
The template creates the appropriate X, Y, or Z target op with i32 result type, obtains any source op `upper_bound`, asks `getIndexOpRange` for a range attribute, attaches it to the target op, then sign-extends or truncates the i32 result to the `LLVMTypeConverter` index bit width before replacing the original operation.

## Dependencies
The header depends on LLVM common conversion patterns, GPU dialect dimension ops, LLVM dialect operations and attributes, and builtin attributes.

## Integration points
NVVM lowering instantiates the template for thread/block/grid/cluster index operations by binding GPU ops to NVVM intrinsic ops. Other GPU backends can reuse the same template by supplying their own X/Y/Z operations that return i32.

## Risks
The template assumes source ops have `getDimension` and optional `getUpperBound` APIs and that target ops return i32. It uses sign extension for widening, so consumers must agree that index values are represented as signed-compatible nonnegative integers. Unsupported or newly added dimensions require updating the switch if the enum expands.

## Test/build signals
Template instantiations in target lowering files provide compile-time coverage. Behavioral tests should inspect X/Y/Z selection, range attribute propagation, and index result truncation or extension for 32-bit and 64-bit configurations.
