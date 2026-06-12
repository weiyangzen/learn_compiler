# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/place_op.rs

## Purpose

This file infers place-producing operators: dereference and indexing. These are distinct from value operators because overloaded `Deref` and `Index` methods return references, while the expression type visible to users is the referenced target. The file resolves builtin and overloaded place operations, records method resolutions and base-expression adjustments, and later converts immutable overloaded place operations to mutable ones when mutable context analysis requires it.

## Important APIs and Data Structures

- `PlaceOp` classifies place operations as `Deref` or `Index`.
- `try_overloaded_deref` and `try_overloaded_place_op` query immutable `Deref`/`Index` operator methods.
- `lookup_derefing` type-checks unary `*` after the operand type has been inferred.
- `lookup_indexing` and `try_index_step` autoderef the base and search for builtin-like or overloaded indexing support.
- `make_overloaded_place_return_type` peels the reference returned by overloaded place methods to produce the expression's visible type.
- `try_mutable_overloaded_place_op` queries `DerefMut` or `IndexMut`.
- `convert_place_op_to_mutable` rewrites an already-resolved overloaded place operation and its autoref adjustment to the mutable variant.

## Control Flow

For dereference, `lookup_derefing` first checks builtin deref with `builtin_deref(true)`. If that succeeds, it returns the pointee type. Otherwise it resolves overloaded `Deref`, registers obligations, writes an immutable autoref adjustment on the operand, records the method resolution, peels the method output reference, and returns the target type.

For indexing, `lookup_indexing` creates an `InferenceContextAutoderef` over the base expression and repeatedly calls `try_index_step`. Each step structurally resolves the current autoderef type, optionally unsizes arrays to slices, creates a fresh index input type, and probes `Index::index`. On success it registers the method, converts autoderef steps into adjustments, adds an autoref to the base, optionally records an unsize pointer cast, writes base adjustments and method resolution, then returns the required index type and element type. The caller in `expr.rs` coerces the actual index expression to the returned index type.

`try_overloaded_place_op` maps `PlaceOp` to immutable lang items `Deref::deref` or `Index::index` and delegates to `lookup_method_for_operator`, treating not-yet-defined opaques as inference variables. The mutable counterpart does the same for `DerefMut::deref_mut` and `IndexMut::index_mut`.

`convert_place_op_to_mutable` is called later by mutability inference. It skips builtin operations, recovers the base type after existing adjustments, resolves the mutable operator method, replaces the stored method resolution, and rewrites the existing autoref adjustment to a mutable reference with the region from the mutable method signature. If the adjustment chain ends with autoref plus unsize, it updates the unsize target as well.

## Dependencies

This file depends on HIR expression IDs, mutability, adjustment types, autoderef tracking, inference table method lookup, lang items, next-solver obligations, and `MethodCallee`. It integrates with `expr.rs` for unary deref and indexing expression inference, and with `mutability.rs` for mutable conversion after initial type inference.

## Integration Points

Expression inference calls `lookup_derefing` and `lookup_indexing` while computing expression types. The returned index type is used for coercing the index expression. Method resolutions and adjustments written here are consumed by diagnostics, IDE features, and the mutability pass. Pattern inference has a separate deref-pattern path but shares the same conceptual trait dependencies. Fallback and obligation selection can be affected by the trait obligations registered during place-op lookup.

## Risks

Overloaded place ops depend on adjustment ordering and method signatures returning references. If an operator method is malformed or adjustment source types drift, the code panics in paths that expect ref inputs. Indexing has a local autoderef implementation noted as almost but not exactly the same as normal method probing, so behavior can diverge. Array-to-slice unsizing registers a const type obligation for the array length; missing that can leave const obligations underconstrained. Mutable conversion relies on recovering the original index method input type imperfectly and comments note known rustc edge cases around coercions and reborrows.

## Test and Build Signals

Tests should cover builtin deref of references and raw pointers where applicable, overloaded `Deref`, indexing arrays/slices/custom `Index`, array-to-slice unsizing, nested autoderef before indexing, mutable assignment through deref/index, `DerefMut` and `IndexMut` conversion, and adjustment chains involving autoref plus unsize. Build signals include stable expression adjustments, method resolutions, and trait obligations for place expressions.
