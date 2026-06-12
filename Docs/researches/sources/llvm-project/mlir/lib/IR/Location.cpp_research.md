# Research: sources/llvm-project/mlir/lib/IR/Location.cpp

## Purpose

`Location.cpp` implements MLIR builtin location attribute behavior. It provides custom storage and APIs for file-line-column ranges, location walking, call-site construction, strict file-line-column checks, fused-location canonicalization, and registration of builtin location attributes with `BuiltinDialect`.

## Important APIs/data structures

- `detail::FileLineColRangeAttrStorage` stores a filename and compact trailing line/column/range integers.
- Generated location attribute classes are included from `BuiltinLocationAttributes.cpp.inc`.
- `LocationAttr::walk()` walks nested location attributes while skipping non-location attributes.
- `LocationAttr::classof()` identifies attributes with the location trait.
- `CallSiteLoc::get(Location name, ArrayRef<Location> frames)` builds nested call-site locations from a callee and frame stack.
- `FileLineColLoc::get()` creates strict file/line/column locations through `FileLineColRange`.
- `isStrictFileLineColLoc(Location)` checks whether a location has exactly file, line, and column fields.
- `FileLineColRange` accessors expose filename, start line/column, and end line/column.
- `FusedLoc::get()` uniquifies and flattens fused locations while preserving metadata.
- `BuiltinDialect::registerLocationAttributes()` registers generated location attributes.

## Control Flow

File-line-column range storage encodes zero to four integer fields with trailing storage. Missing fields are interpreted as defaults: absent columns become zero, end column defaults to start column, and end line defaults to start line. `FileLineColLoc::get()` delegates to `FileLineColRange::get()` and casts to the strict location form.

Location walking uses `AttrTypeWalker` in preorder, invoking the callback only for nested `LocationAttr` instances and skipping other attribute subtrees. Call-site construction folds a frame array from innermost to outermost so the final location represents `name` called from the nested caller chain.

`FusedLoc::get()` decomposes nested fused locations when metadata matches, removes `UnknownLoc`, deduplicates with `SmallSetVector`, and simplifies empty or singleton fused locations. If metadata exists and all locations are unknown, it preserves metadata by creating a fused location containing `UnknownLoc`; otherwise singleton locations without metadata collapse to the location itself.

## Dependencies

The file depends on location declarations, attribute support, builtin attributes and dialect registration, MLIR context, attribute/type walking, LLVM trailing objects, pointer-int pairs, hashing, set vectors, and generated builtin location attribute definitions.

## Integration Points

Locations are attached to operations, diagnostics, parser/printer output, bytecode, and transformation-generated IR. `Diagnostics.cpp` searches locations for `FileLineColLoc` and call-site information. `BuiltinDialectBytecode.cpp` serializes `FileLineColRange`. `BuiltinDialect.cpp` aliases location attributes as `loc` in assembly.

## Risks

Compact range storage has edge cases for zero-field and partial-field locations; equality and accessors must agree on default interpretation. `FusedLoc` canonicalization must not drop metadata. Decomposing nested fused locations only when metadata matches avoids changing semantic grouping. Location walking must skip non-location attributes to avoid surprising traversal through arbitrary metadata payloads.

## Test/build signals

Build signals include generated `MLIRBuiltinLocationAttributesIncGen` and successful compilation into `MLIRIR`. Tests should cover file-only, file-line, file-line-column, same-line ranges, multi-line ranges, strict-location checks, call-site frame nesting, fused-location flattening/deduplication, metadata preservation, unknown-location simplification, diagnostics using file locations, and bytecode/textual round trips.
