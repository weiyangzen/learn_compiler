# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/Transforms/Passes.td

## Purpose

`Passes.td` declares the XeGPU pass pipeline surface: pass names, summaries, dependent dialects, and pass options.

## Important APIs and Data Structures

Passes include `xegpu-subgroup-distribute`, `xegpu-propagate-layout`, `xegpu-wg-to-sg-distribute`, `xegpu-blocking`, `xegpu-vector-linearize`, `xegpu-optimize-peephole`, and `xegpu-sg-to-wi-distribute-experimental`. `xegpu-propagate-layout` defines options `print-analysis-only`, `layout-kind`, and `index-bitwidth`.

## Control Flow

TableGen converts these declarations into pass factory and registration code. At runtime, pipelines instantiate passes by their command-line names, load dependent dialects, and pass option values to implementations.

## Dependencies

It includes `mlir/Pass/PassBase.td`. Dependent dialect lists reference memref, XeGPU, vector, index, arith, gpu, scf, and ub dialects depending on pass behavior.

## Integration Points

The pass declarations integrate with `Passes.h`, C API generation, documentation generation, and command-line pass pipelines. They coordinate with layout utility APIs and XeGPU op/type definitions.

## Risks

Incorrect dependent dialects can cause parse/materialization failures during pass execution. Option defaults, especially `layout-kind = "lane"` and `index-bitwidth = 64`, affect layout propagation semantics. Pipeline names are external API and should be changed cautiously.

## Test/Build Signals

Signals include generated pass declarations compiling, `mlir-opt --pass-pipeline` recognizing every pass, option parsing tests for layout propagation, and IR tests confirming each pass loads all dialects needed by its rewrites.
