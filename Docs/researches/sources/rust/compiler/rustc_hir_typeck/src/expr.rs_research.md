# Research: sources/rust/compiler/rustc_hir_typeck/src/expr.rs

## Purpose

This file implements most expression type checking for `rustc_hir_typeck` through methods on `FnCtxt<'a, 'tcx>`. It is the central dispatcher from HIR `ExprKind` nodes to expression-specific typing logic, while also recording type results, adjustments, method calls, field indices, functional record update metadata, deferred checks, and diagnostics needed by later compiler phases.

The file handles ordinary expression forms such as literals, paths, calls, method calls, assignments, control-flow expressions, arrays, tuples, structs, fields, indexing, casts, inline assembly, `yield`, `become`, unsafe binder casts, and `offset_of`. It also contains a large amount of user-facing recovery and suggestion logic for expression type errors.

## Important APIs and Data Structures

- `FnCtxt::check_expr_with_expectation`, `check_expr`, `check_expr_with_hint`, `check_expr_has_type_or_error`, and `check_expr_coercible_to_type_or_error` are the core entry points for expression checking with different expectation and enforcement strengths.
- `FnCtxt::check_expr_kind` dispatches by `hir::ExprKind` and returns the inferred or checked `Ty<'tcx>`.
- `Expectation<'tcx>` guides inference and coercion, especially for branch expressions, array literals, tuple literals, calls, and casts.
- `Needs` marks contexts such as mutable places; `check_expr_with_expectation_and_needs` triggers conversion of implicit derefs to mutable derefs for assignment and asm outputs.
- `CoerceMany` is used to compute least-upper-bound/coercion behavior for branches, loops, arrays, and similar multi-expression constructs.
- `BreakableCtxt` is used by loop, break, and control-flow checking to collect break values and decide loop expression type/divergence.
- `TypeckResults` side effects are written through helpers such as `write_ty`, `write_field_index`, `write_method_call_and_enforce_effects`, `apply_adjustments`, `fru_field_types_mut`, and `offset_of_data_mut`.
- Deferred queues include cast checks, repeat-expression checks, and inline asm checks, allowing this file to continue inference before enforcing constraints that need resolved types.
- Diagnostic helpers include `report_unknown_field`, `report_missing_fields`, `report_private_fields`, `ban_nonexisting_field`, `ban_private_field_access`, `ban_take_value_of_method`, `no_such_field_err`, `suggest_await_on_field_access`, and indexing-related fulfillment error reporting.

## Control Flow

The normal path starts in `check_expr_with_expectation_and_args`. It logs expression snippets in verbose-internals mode, warns about unreachable expressions, resets and restores the current divergence state, dispatches to either `check_expr_path` with call-argument context or `check_expr_kind`, resolves inference variables where possible, marks expressions of type `!` as diverging when they are guaranteed reads, records the final type in typeck results, and merges divergence with the previous state.

`check_expr_kind` is the main expression switch. It delegates to specialized helpers for each HIR expression form. Simple wrappers such as `DropTemps` and `Use` check their inner expressions with the current expectation. Compound expressions usually check subexpressions with inferred or expected types, apply coercions, register obligations, and return a constructed type.

Control-flow expressions manage divergence and coercion explicitly. `check_expr_if` requires a boolean condition, checks then/else branches under an adjusted expectation, coerces branch results, and computes divergence from the condition and branches. `check_expr_loop` creates a breakable context for `loop`, suppresses value breaks for `while` and `for`, checks the body, and returns either the break-value coercion result or unit. `check_expr_break`, `check_expr_continue`, `check_expr_return`, and `check_expr_become` integrate with enclosing contexts and return types.

Assignment and place-sensitive expressions first type the left side with `Needs::MutPlace`, then type and coerce the right side, validate the left side is syntactically assignable, require sizedness where applicable, and return unit. Special diagnostics handle likely `==` typos in boolean contexts, missing semicolons before multiline `*place = value`, and deref suggestions for assigning through mutable references.

Aggregate expressions use expectations to guide element and field typing. Array literals coerce each element to a common element type and suggest array lengths in matching annotations. Repeats lower and resolve the count, type the repeated element, defer the `Copy`/repeat validation, and construct an array type. Tuples check element-wise against tuple expectations. Struct literals resolve the constructor path, validate non-exhaustive and private fields, map HIR fields to ADT field indices, check each field expression against the declared field type, handle missing or duplicate fields, and store FRU field types for base/default update syntax.

Field access and indexing perform resolution-heavy loops. `check_expr_field` checks and structurally resolves the base type, autoderefs through possible candidates, accepts ADT and tuple fields, applies autoderef adjustments to the base expression, records the selected field index, registers autoderef obligations, and returns the field type. If no field works, it distinguishes private fields, method-value mistakes, primitive field access, raw pointer deref suggestions, future `.await` suggestions, array indexing suggestions, nested-field suggestions, and associated-function confusion. `check_expr_index` checks base and index expressions, probes built-in or overloaded indexing, coerces the index to the expected index type, points trait fulfillment errors at the index span, and emits tuple/raw-pointer-specific diagnostics on failure.

`check_expr_cast` lowers the target type, checks the source with `ExpectCastableToType`, and defers full cast validation. `check_expr_unsafe_binder_cast` implements `wrap_binder!` and `unwrap_binder!` behavior, validating unsafe binder types and instantiating binders with fresh variables. Inline asm checks each operand according to input/output mutability, enforces sizedness, performs limited early coercions for inputs, handles labels as unit-or-diverging blocks, and returns `!` or `()` based on asm options.

`check_expr_offset_of` lowers the container type, walks field and enum-variant components, validates feature gates for enum and slice-related offset use, checks field visibility/stability and sized/static-alignment requirements, records field indices for later use, and returns `usize`.

## Dependencies

This file depends heavily on compiler middle-end and HIR APIs:

- `rustc_hir` expression, path, block, field, inline asm, and desugaring structures.
- `rustc_middle::ty` for ADTs, generics, inference variables, obligations, adjustments, alias/opaque handling, tuple/array/ref/pointer types, and type visitation.
- `rustc_middle::ty::adjustment` for `Adjustment`, `Adjust`, and two-phase borrow/coercion settings.
- `rustc_infer` and `rustc_trait_selection` for inference, obligations, trait lookup, and fulfillment diagnostics.
- `rustc_errors`, `rustc_session`, and local `crate::errors` definitions for structured diagnostics and suggestions.
- Local type-checking modules through `crate::{FnCtxt, Diverges, Needs, TupleArgumentsFlag, CoroutineTypes, GatherLocalsVisitor, ...}` plus helpers from call checking, method lookup, operator checking, coercion, and declaration checking.

## Integration Points

- It writes expression and node types into `TypeckResults`, making it a producer for writeback, MIR construction, borrow checking, lint passes, and diagnostics.
- It records adjustments and selected fields that `expr_use_visitor.rs` later consumes to construct places and classify moves, copies, borrows, mutations, and fake reads.
- It creates trait obligations and registers predicates that the fulfillment machinery resolves later.
- It interfaces with method resolution through `lookup_method`, overloaded indexing through `lookup_indexing`, overloaded deref through autoderef machinery, and call checking through `check_argument_types`.
- It drives diagnostic recovery by keeping type checking moving after errors, frequently returning error types or expected types to avoid cascaded missing-type failures.
- It stores deferred cast, repeat, and asm checks for later phases once inference has more information.
- It consults language items and feature gates for `Sized`, `Default`, `Range`, `Index`, `Future`, `offset_of_enum`, `offset_of_slice`, default field values, unsafe binders, and type-changing struct update.

## Risks

- The file couples typing, inference side effects, diagnostics, feature gates, and result recording. A localized change can affect later phases through `TypeckResults`, not only the immediate returned type.
- Field access and struct literal logic rely on consistently recording `field_indices`; missing or stale indices can break place construction in expression-use analysis.
- Autoderef and adjustment application must match method lookup and place analysis. Incorrect adjustments can produce wrong borrow/move behavior or misleading diagnostics.
- Divergence tracking is intentionally reset and merged around expression checking. Changes in warning order or never-type reads can alter unreachable-code lints and branch/loop typing.
- Diagnostic recovery intentionally checks subexpressions after errors. Skipping recovery checks can suppress useful follow-on errors or create missing typeck result entries.
- FRU and default-field behavior is feature-gated and interacts with generic inference. Type-changing update logic uses fresh args and subtyping to guide base-expression checking; incorrect constraints could accept invalid updates or reject valid coercions.
- Indexing diagnostics perform shallow trait-impl probing and fulfillment reporting. Over-broad probing risks compile-time cost; under-broad probing reduces actionable errors.
- `offset_of` walks nested fields and enum variants while recording partial data even after errors. Consumers must tolerate partial records.

## Test and Build Signals

- This file is compiled as part of the Rust compiler's `rustc_hir_typeck` crate; any signature drift in `FnCtxt`, HIR expression variants, typeck result fields, or adjustment APIs should fail normal compiler builds.
- Expression-focused UI tests should cover assignment diagnostics, field and private-field errors, tuple/array/indexing suggestions, struct literals and FRU, unreachable-code behavior, casts, inline asm operands, `yield`, `become`, unsafe binder casts, and `offset_of`.
- Borrow/use regressions may surface outside this file because `expr_use_visitor.rs` relies on field indices, adjustments, and expression types written here.
- Feature-gated paths need both enabled and disabled tests, especially default field values, type-changing struct update, enum/slice `offset_of`, and unsafe binder behavior.
- Since many functions recover after errors, useful tests should inspect emitted diagnostics and absence of ICEs, not only successful type checking.
