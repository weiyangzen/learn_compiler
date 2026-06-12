# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/IR/ShapeOps.td

## Purpose
Defines the Shape dialect operation set for symbolic shape/size computation, extent tensor conversion, runtime assertions via witnesses, and shape-function regions.

## Important APIs/data structures
- Arithmetic/comparison operations: `add`, `div`, `mul`, `min`, `max`, `shape_eq`, `is_broadcastable`.
- Shape construction/query operations: `const_shape`, `const_size`, `from_extents`, `from_extent_tensor`, `shape_of`, `dim`, `get_extent`, `rank`, `num_elements`, `to_extent_tensor`, `value_as_shape`.
- Shape combination/refinement operations: `broadcast`, `meet`, `concat`, `split_at`, `any`, `with_shape`, `value_of`.
- Region/function operations: `reduce` with `shape.yield`, `function_library`, `shape.func`, and `shape.return`.
- Constraint/witness operations: `assuming_all`, `assuming`, `assuming_yield`, `cstr_broadcastable`, `cstr_eq`, `cstr_require`, and `const_witness`.
- Many ops declare folders, canonicalizers, verifiers, cast interfaces, region-branch interfaces, or function interfaces.

## Control flow
Most ops are pure SSA computations over shape-like values. `shape.reduce` iterates conceptually over extents using a region and `shape.yield`. `shape.assuming` gates a region on witness values and models ordering/information flow for assertions. `shape.func` and `shape.function_library` provide symbol-based shape functions used by outlining and shape reification.

## Dependencies
Depends on Shape base types plus call, cast, control-flow, infer-type, side-effect, op assembly, function, and symbol interfaces.

## Integration points
Used by shape reification, Tensor/Arith lowering, constraint removal, shape computation outlining, canonicalization, and dialects that need symbolic shape functions. The generated classes are included by `Shape.h`.

## Risks
- Undefined behavior is intentionally specified for some combinations, such as extent tensor error cases or negative `size` conversions.
- Witness/assuming ops should be removed before final executable lowering; retaining them too late can block lowering.
- Region ops require operand/result type consistency; verifier coverage is critical.
- Shape values can be invalid, unranked, or partially unknown, so folders and rewrites must preserve error semantics.

## Test/build signals
Tests should cover parser/printer forms, folders/canonicalizers, verifier failures, broadcast and constraint semantics, reduce region verification, function-library symbol behavior, and lowering passes that remove/outline Shape computations.
