# Research: sources/llvm-project/mlir/lib/IR/BuiltinAttributeInterfaces.cpp

## Purpose

`BuiltinAttributeInterfaces.cpp` implements generated builtin attribute interface hooks plus utility methods for `ElementsAttr` indexing and `MemRefLayoutAttrInterface` affine-layout verification and stride/offset extraction.

## Important APIs/data structures

- Includes generated interface definitions from `mlir/IR/BuiltinAttributeInterfaces.cpp.inc`.
- `ElementsAttr::getElementType` and `getNumElements` forward to the shaped type.
- `ElementsAttr::isValidIndex` validates rank and bounds, including the scalar rank-0 index `{0}` special case.
- `ElementsAttr::getFlattenedIndex` converts a valid multidimensional index into row-major flat index.
- `detail::verifyAffineMapAsLayout` checks affine map dimension count against memref rank.
- `extractStridesFromTerm`, `extractStrides`, and `getStridesAndOffset` analyze affine layout expressions into stride expressions and offset.
- `detail::getAffineMapStridesAndOffset` converts stride/offset expressions into static integers or `ShapedType::kDynamic`.

## Control Flow

Index validation first checks scalar and rank cases, then ensures every index is within the corresponding shape dimension. Flattening walks dimensions from innermost to outermost, accumulating `index[i] * dimMultiplier`.

Stride extraction accepts identity maps and one-result maps. Identity maps use `makeCanonicalStridedLayoutExpr`; non-identity maps simplify the map result, recursively decompose additions and multiplications, reject ceildiv/floordiv/mod, and accumulate dimension coefficients into stride slots and non-dimension terms into offset. Final expressions are simplified, and only affine constants become static integer strides/offsets.

## Dependencies

The file depends on builtin attribute interfaces, builtin types, diagnostics, affine expressions/maps, shaped types, and LLVM `Sequence`. It uses `LogicalResult`, `function_ref<InFlightDiagnostic()>`, and affine simplification helpers.

## Integration Points

`ElementsAttr` indexing supports dense/sparse/resource element access and validation. Memref layout verification and stride extraction are used by memref type/layout utilities and consumers that need canonical strided metadata from affine map layouts. The generated include connects this file to TableGen-defined builtin attribute interfaces.

## Risks

Stride extraction intentionally rejects non-strided affine forms with div/mod, so callers must handle failure. Dynamic symbols or non-constant stride/offset expressions are reported as `ShapedType::kDynamic`, which can lose symbolic detail. The scalar `{0}` special case in `isValidIndex` differs from strict rank-size matching and should be preserved in tests. The comment example describes strides convention, making accidental dimension-order changes especially risky.

## Test/build signals

Build requires the generated `BuiltinAttributeInterfaces.cpp.inc`. Tests should cover rank-0 and ranked index validation, row-major flattening, layout rank mismatch diagnostics, identity-layout stride extraction, custom affine stride/offset extraction, dynamic symbol handling, and rejection of div/mod-based layouts.
