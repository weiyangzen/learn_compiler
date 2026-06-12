# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/TransformOps/XeGPUTransformOps.td

## Purpose

`XeGPUTransformOps.td` defines transform dialect operations that manipulate XeGPU IR from transform scripts. These ops navigate to XeGPU loads, set anchor layouts, set GPU launch dimensions, insert prefetches, and request layout conversions.

## Important APIs and Data Structures

Defined ops are `transform.xegpu.get_load_op`, `transform.xegpu.set_anchor_layout`, `transform.xegpu.set_gpu_launch_threads`, `transform.xegpu.insert_prefetch`, and `transform.xegpu.convert_layout`. They use transform handles, value handles, dynamic/static index lists, `OpFoldResult` helpers, generated builders, and custom `apply` declarations returning `DiagnosedSilenceableFailure`.

## Control Flow

Transform scripts pass handles into these ops. Navigation finds producer load ops. Layout setters build mixed static/dynamic layout parameters and mutate anchor layout attributes. GPU launch thread setters override launch operands. Prefetch insertion emits `xegpu.prefetch_nd` near looped loads. Layout conversion inserts an `xegpu.convert_layout` before use and returns a handle to it.

## Dependencies

It depends on Transform dialect attributes, types, interfaces, side-effect interfaces, `OpBase.td`, and the Transform dialect dynamic index list parser/printer support used by custom assembly formats.

## Integration Points

The generated ops integrate transform scripts with XeGPU layout propagation, prefetch insertion, and GPU launch tuning. They are registered through `XeGPUTransformOps.h` and implemented in the corresponding transform op source.

## Risks

Handle typing and payload assumptions are strict: applying a layout op to a non-anchor operation or a prefetch insertion to a load outside an expected loop must return useful silenceable failures. Static/dynamic operand segment bookkeeping must match generated assembly formats.

## Test/Build Signals

Build signals include generated op declarations/definitions compiling. Test signals include transform script parser/printer round trips, application failure diagnostics, mutation of anchor layout attributes, correct `gpu.launch` thread replacement, and prefetch/layout-conversion IR checks.
