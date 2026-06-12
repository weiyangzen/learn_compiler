# Research: sources/rust/compiler/rustc_hir_typeck/src/place_op.rs

## Purpose

`place_op.rs` implements type checking and post-processing for place operations: dereference (`*x`) and indexing (`x[i]`). It resolves built-in and overloaded `Deref`/`Index` operations, records operand adjustments and method calls, emits negative-index diagnostics, and later converts immutable overloaded place operations into mutable `DerefMut`/`IndexMut` operations when a context requires a mutable place.

The file exists because place expressions are first type-checked without always knowing whether the place will need mutable access. A second conversion pass updates overloaded deref/index calls and their autoref adjustments once mutability is known.

## Important APIs and Data Structures

- `FnCtxt::lookup_derefing` type-checks `*operand` after the operand has been typed. It returns a built-in deref target when possible, otherwise tries overloaded `Deref`.
- `FnCtxt::lookup_indexing` type-checks `base[index]` after both expressions have been typed. It runs an autoderef search and delegates each step to `try_index_step`.
- `FnCtxt::try_overloaded_place_op` resolves immutable overloaded `Deref` or `Index` using the relevant lang item and operator method.
- `FnCtxt::convert_place_derefs_to_mutable` walks a place expression chain and converts recorded overloaded deref/index operations to mutable variants where possible.
- `FnCtxt::convert_place_op_to_mutable` updates a single overloaded place operation from immutable to mutable and rewrites the base autoref adjustment to `&mut`.
- `try_mutable_overloaded_place_op` mirrors immutable lookup for `DerefMut` or `IndexMut`.
- `PlaceOp` identifies whether the operation is deref or index.
- Typeck adjustment structures such as `Adjustment`, `Adjust`, `AutoBorrow`, `DerefAdjustKind`, `OverloadedDeref`, and `PointerCoercion` are central to the recorded semantics.

## Control Flow

`lookup_derefing` first checks `builtin_deref(true)` on the operand type. If that succeeds, the built-in target type is returned. Otherwise it calls `try_overloaded_deref`, registers the returned obligations, applies an immutable autoref adjustment to the operand, computes the overloaded place return type, records the method call and effect checks, and returns the dereferenced target.

`lookup_indexing` constructs an autoderef iterator from the base expression and base type. It repeatedly advances autoderef and calls `try_index_step` until a step succeeds or the search ends. Obligations accumulated by autoderef are registered after the loop.

`try_index_step` structurally resolves the current autoderef type. It first diagnoses negative integer literal indexing on vectors, slices, and arrays, suggesting `len() - n` style access where a base snippet is available. It then tries two forms: the adjusted type directly, and an array-unsized-to-slice form. For array unsizing it registers a `ConstArgHasType` obligation for the array length. It performs overloaded `Index` lookup with a fresh index input type. On success it registers obligations, applies autoderef adjustments to the base, adds an immutable autoref, optionally adds unsizing, records the method call and effects, and returns the selected index type plus element type.

`try_overloaded_place_op` and `try_mutable_overloaded_place_op` are small method-lookup wrappers. They map `PlaceOp::Deref` to `deref`/`deref_mut` lang items and `PlaceOp::Index` to `index`/`index_mut`, treating not-yet-defined opaques as inference variables.

`convert_place_derefs_to_mutable` starts from a place expression and gathers a chain of field, index, and unary-deref expressions. It then walks from the base outward. For recorded overloaded autoderef adjustments, it attempts `DerefMut` lookup, updates the `OverloadedDeref` mutability, enforces effects, and emits a special error when automatic `DerefMut` would apply to a `ManuallyDrop` union field. For explicit index or deref expression nodes, it calls `convert_place_op_to_mutable`.

`convert_place_op_to_mutable` skips built-in operations. For overloaded operations it recovers the base type from adjusted base expression type, recovers the original index argument type from recorded node generic arguments for `Index`, tries mutable lookup, writes the mutable method call, and then rewrites the base expression's autoref adjustment to an `&mut` reference with the method's region. If an autoref is followed by unsizing, the unsize target is also corrected.

## Dependencies

The file depends on HIR expression shapes, the `Autoderef` iterator from `rustc_hir_analysis`, inference obligations from `rustc_infer`, type adjustments from `rustc_middle::ty::adjustment`, language items for `Deref`, `DerefMut`, `Index`, and `IndexMut`, and local method lookup through `FnCtxt`.

It uses `TypeckResults` extensively for reading and mutating expression adjustments, determining whether an expression was an overloaded method call, reading adjusted expression types, and recovering node generic arguments for an index operation.

## Integration Points

`expr.rs` calls `lookup_derefing` for unary deref expressions and `lookup_indexing` for index expressions. Assignment, method receivers, and other mutable-place contexts call `convert_place_derefs_to_mutable` after an expression has already been typed as a place.

Successful overloaded place operations write method-call data and effect checks, which later writeback and MIR lowering consume. Adjustment records created here must correspond to the source expression nodes so later conversion can find and rewrite them.

The file also integrates with diagnostics by producing negative-index errors and the union/`ManuallyDrop` auto-`DerefMut` diagnostic.

## Risks

The mutable conversion pass is delicate because it mutates previously recorded immutable semantics. If adjustments are rewritten in place while typeck results are borrowed, method lookup can conflict with borrows; the code avoids this by removing and reinserting adjustment vectors. Changes must preserve that ordering.

Index argument type recovery intentionally uses node generic arguments rather than the index expression's final type. Coercions and reborrows can make expression types differ from the trait argument type; using the wrong source can cause region-checking failures.

Autoderef and overloaded place lookup need to agree with method probing but are not fully shared with it. Changes to one search strategy can create inconsistencies in which types are considered indexable or dereferenceable.

Array unsizing during indexing adds a const-argument obligation and a pointer coercion adjustment. Missing either can break indexing `[T; N]` through `Index` or produce invalid adjustment chains.

## Test and Build Signals

Relevant tests include built-in deref/indexing, overloaded `Deref`/`Index`, mutable indexing through `IndexMut`, mutable deref through `DerefMut`, array-to-slice indexing, negative index diagnostics, method receivers requiring mutable reborrows, and union `ManuallyDrop` deref-mut restrictions.

Build signals include clean `rustc_hir_typeck` compilation and no ICEs from missing method-call records or malformed adjustment chains. MIR lowering and borrow checking are important downstream signals because they validate that recorded adjustments and mutable conversions match actual place semantics.
