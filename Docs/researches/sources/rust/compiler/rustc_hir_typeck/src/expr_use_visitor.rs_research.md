# Research: sources/rust/compiler/rustc_hir_typeck/src/expr_use_visitor.rs

## Purpose

This file implements `ExprUseVisitor`, a delegate-driven HIR body walker that classifies how expressions and patterns use places. It converts typed HIR expressions, adjustments, patterns, and closure captures into callbacks for consumes, copies, clone-like uses, borrows, mutations, bindings, and fake reads.

The visitor is used during type checking through `FnCtxt` and can also be used from lint contexts such as Clippy through `LateContext`. Its primary job is to produce a semantic view of place use that is close enough to MIR lowering for borrow checking and diagnostics while still operating on HIR plus typeck results.

## Important APIs and Data Structures

- `Delegate<'tcx>` is the callback interface. Implementors receive `consume`, `use_cloned`, `borrow`, `copy`, `mutate`, `bind`, and `fake_read` events for `PlaceWithHirId<'tcx>` values.
- The blanket `Delegate` implementation for `&mut D` forwards callbacks and lets callers pass mutable delegate references.
- `TypeInformationCtxt<'tcx>` abstracts over sources of type information. It supplies `TypeckResults`, type resolution, structural type resolution, error/taint checks, `Copy` and `UseCloned` tests, the body owner, and `TyCtxt`.
- `TypeInformationCtxt` has implementations for `&FnCtxt<'_, 'tcx>` and `(&LateContext<'tcx>, LocalDefId)`, allowing the same visitor to run during typeck and linting.
- `ExprUseVisitor<'tcx, Cx, D>` stores the type-information context, a `RefCell<D>` delegate, and the body owner's mentioned upvars.
- Public construction and entry points are `ExprUseVisitor::new`, `ExprUseVisitor::for_clippy`, `consume_body`, `consume_expr`, `consume_or_clone_expr`, and `walk_expr`.
- Place construction is based on `PlaceWithHirId`, `Place`, `PlaceBase`, `Projection`, and `ProjectionKind` from `rustc_middle::hir::place`.
- The helper `expr_place` categorizes one expression as a place for diagnostic suggestions using a no-op `ExprPlaceDelegate`.

## Control Flow

`consume_body` first treats parameters as rvalues with adjusted pattern types, emits fake reads for parameter patterns, walks parameter patterns, then consumes the body tail expression. For an expression, `consume_expr` categorizes the expression as a place, emits either `copy` or `consume` based on `Copy`, and then walks subexpressions. `consume_or_clone_expr` adds `UseCloned` handling for `x.use`-style semantics: copy if `Copy`, use-cloned if known to implement `UseCloned`, otherwise consume.

`walk_expr` begins by walking automatic adjustments for the expression. It then pattern matches on `hir::ExprKind` and recursively classifies child uses. Paths do not recurse. Field and deref expressions walk their bases as places. Index expressions walk the indexed base and consume the index. Calls consume callee and arguments. Method calls consume receiver and arguments. Address-of borrows the base with the relevant mutability. Assignments mutate the left side and consume the right side. Assignment operators mutate the left side unless the operation is method-call based, in which case the left side is consumed as an argument. Struct expressions consume explicit field values and selectively consume missing fields from a functional update base. Matches fake-read the scrutinee, walk the scrutinee, then walk each arm pattern, guard, and body. Closures delegate to capture walking instead of descending into the nested body.

`walk_adjustment` interprets typeck adjustments before ordinary expression traversal. Pointer and never-to-any adjustments consume or copy the prior place. Built-in and pin derefs are place projections only. Overloaded derefs borrow the receiver. Borrow adjustments emit delegate borrow callbacks. After each adjustment, `cat_expr_adjusted` updates the current place to reflect the adjusted type or projection.

Statement and block walking are straightforward: let statements use `walk_local`, nested items are skipped, expression statements are consumed, and blocks walk statements followed by an optional consumed tail expression. `walk_local` walks the initializer, categorizes it, runs an optional caller callback, fake-reads the scrutinee, walks the pattern, and then walks a `let-else` block if present.

Pattern handling is centered on `walk_pat` and `cat_pattern`. `walk_pat` invokes `cat_pattern` with a callback that decides which delegate action each pattern implies. Bindings emit `bind` for the local binding place, optionally read the discriminant for guarded arms, then either borrow or consume/copy the matched place depending on binding mode. Constant, literal, range, multivariant ADT, never, and some slice patterns emit discriminant reads. Deref patterns may borrow at the deref-pattern level depending on `deref_pat_borrow_mode`.

`cat_pattern` recursively maps a pattern to a place path. It first applies pattern adjustments such as built-in deref, overloaded deref, and pin deref, then invokes the operation callback on the adjusted place and current pattern. Tuple, tuple-struct, struct, or-pattern, binding-with-subpattern, guard, ref/box/deref, and slice patterns recurse with field, downcast, deref, index, or subslice projections. The logic deliberately mirrors MIR lowering closely enough that capture and borrow data stay compatible.

Closure capture handling in `walk_captures` reads `closure_fake_reads` and `closure_min_captures` from typeck results. It filters captures local to nested closures, rewrites upvar bases to the enclosing closure when needed, reconstructs `PlaceWithHirId` values for minimal captures, and emits consume/copy, use-cloned/copy, or borrow events based on `UpvarCapture`.

The `cat_*` helpers categorize expressions and patterns into places. `cat_expr` applies recorded expression adjustments, while `cat_expr_unadjusted` handles explicit deref, field, index, path, type ascription, unsafe binder unwrap, and rvalue expressions. `cat_res` maps HIR resolutions to rvalues, statics, locals, or upvars. `cat_projection`, `cat_deref`, `cat_overloaded_place`, and `pat_deref_place` build projection paths for fields, indices, derefs, opaque casts, and deref-pattern temporaries.

## Dependencies

This file depends on:

- `rustc_hir` expressions, statements, bodies, patterns, pattern expressions, inline asm operands, closures, and upvars.
- `rustc_middle::hir::place` for the canonical place representation and projections used by delegate callbacks.
- `rustc_middle::ty` and typeck results for expression types, adjusted types, pattern adjustments, binding modes, closure captures, fake reads, and type predicates such as `Copy` and `UseCloned`.
- `rustc_middle::ty::adjustment` and `DerefAdjustKind` for expression adjustment walking.
- `rustc_middle::mir::FakeReadCause` for fake-read classification.
- `rustc_lint::LateContext` for the Clippy-facing context implementation.
- `FnCtxt` for typeck-time type resolution, structural resolution, trait tests, body owner information, and compiler context access.

## Integration Points

- It consumes `TypeckResults` produced by expression and pattern type checking, especially expression adjustments, field indices, qpath resolutions, pattern binding modes, pattern adjustments, skipped ref patterns, closure fake reads, and minimal captures.
- Delegates supplied by type checking, borrow checking preparation, lints, or diagnostics define the actual effect of each discovered use.
- The visitor must stay aligned with MIR lowering semantics for patterns, closure captures, fake reads, overloaded derefs, and match ergonomics; comments explicitly warn that divergence from MIR lowering can produce obscure language semantics or ICEs.
- `expr_place` gives other diagnostics a way to reuse the same place categorization without observing use callbacks.
- The Clippy constructor allows lints to reuse the visitor outside the full `FnCtxt` by relying on already-computed typeck results and `LateContext`.

## Risks

- The visitor assumes typeck results are complete and internally consistent. Missing types, missing field indices, or absent binding modes become bugs unless the context is already tainted by earlier errors.
- Place categorization must match the adjustments written by expression checking. If `expr.rs` changes how fields, indices, derefs, or overloaded operations record results, this visitor may emit wrong projections or panic.
- Pattern walking is subtle because match ergonomics, deref patterns, skipped ref patterns, pin derefs, overloaded derefs, and guards all affect whether the visitor should borrow, copy, consume, or fake-read a place.
- Closure capture filtering must distinguish locals of nested closures from captures of enclosing closures. Incorrect filtering can over-capture, under-capture, or report use spans against the wrong closure.
- The `Delegate` default behavior treats copies as immutable borrows and bindings as mutations. Delegate implementors that need stronger distinctions must override those defaults.
- `RefCell` delegate mutation makes recursive helper calls ergonomic, but incorrect reentrant borrow patterns in new code could panic at runtime.
- Some behavior is intentionally conservative, such as treating unknown `UseCloned` cases as moves and allowing extra accesses compared with MIR when exact checks are cumbersome. This can affect diagnostics and lints.

## Test and Build Signals

- Build failures should catch changes to HIR variants, adjustment kinds, place projection APIs, typeck result field names, or `FnCtxt`/`LateContext` type-information methods.
- Regression tests should exercise move/copy/borrow classification for fields, indexing, autoderef/autoref, overloaded deref and index, assignments, inline asm operands, struct update syntax, matches with guards, let-else, deref patterns, slice patterns, or-patterns, pin/ref patterns, and closure captures.
- Diagnostics that call `expr_place` should be tested after changes to place categorization, especially field/index/deref suggestions.
- Clippy or lint integration should be checked when `TypeInformationCtxt` changes, because the `LateContext` implementation has different error behavior from `FnCtxt`.
- ICE-avoidance tests are important for erroneous programs, since this visitor often relies on `tainted_by_errors` to avoid panicking when typeck results are missing due to previous errors.
