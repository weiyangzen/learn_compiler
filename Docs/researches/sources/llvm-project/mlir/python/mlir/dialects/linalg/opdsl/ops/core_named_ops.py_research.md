# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/ops/core_named_ops.py

## Purpose
Declarative catalog of core Linalg named operations written in the Python OpDSL.

## Important APIs/Data Structures
Many `@linalg_structured_op` callables covering elementwise, fill, matmul/vector contractions, quantized ops, convolutions, depthwise convolutions, pooling, and RNG fill; uses interface/definition metadata.

## Control Flow
Importing the module executes decorators that register operands, evaluate DSL bodies, capture comprehensions, and return `DefinedOpCallable` objects; IR is emitted later when callables are invoked.

## Dependencies
Wildcard import from `..lang` for all OpDSL syntax, type variables, dimensions, symbols, functions, and metadata helpers.

## Integration Points
Imported into public `linalg` namespace and dumped by `dump_oplib.py` for YAML/TableGen generation.

## Risks
Large declarative surface makes indexing/layout mistakes high impact; import depends on the whole OpDSL stack; name collisions with built-ins are intentional but affect custom ops.

## Test/Build Signals
Convert every callable to `LinalgOpConfig`, snapshot YAML, and emit representative elementwise, contraction, convolution, pooling, fill, and quantized ops.
