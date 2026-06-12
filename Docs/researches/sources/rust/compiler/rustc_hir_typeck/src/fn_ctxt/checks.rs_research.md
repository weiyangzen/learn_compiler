# Research: sources/rust/compiler/rustc_hir_typeck/src/fn_ctxt/checks.rs

## Purpose

`checks.rs` contains much of `FnCtxt`'s expression, statement, declaration, block, literal, call-argument, and deferred-check logic for HIR type checking. It is the place where already-lowered function-context state is applied to concrete HIR fragments: local declarations are checked against patterns and initializers, blocks are coerced to expected result types, literals receive concrete or inference types, repeat expressions and inline asm/casts are validated after initial inference, and function/method/constructor calls are checked against formal signatures.

The largest subsystem in the file is call-argument checking and diagnostics. `check_argument_types` first performs the real type checking/coercion work for the diagonal argument-to-parameter mapping, then builds richer argument-matrix diagnostics when the call is unsatisfied. The later helper contexts translate mismatches into missing, extra, swapped, reordered, tuple-wrapping, generic-mismatch, and confusable-method suggestions.

## Important APIs and Data Structures

- `GenericIdx` is a local index newtype used when relating HIR generic parameters to function parameters for generic mismatch labels.
- `FnCtxt::check_casts`, `check_asms`, and `check_repeat_exprs` drain deferred work queues held on `TypeckRootCtxt`/`FnCtxt` state and run post-pass validation.
- `FnCtxt::check_argument_types` is the central call checking API. It accepts the call span/expression, formal input/output types, parent expectation, provided HIR arguments, C variadic flag, tuple-argument mode, and optional callee `DefId`.
- `FnCtxt::check_expr_lit`, `check_struct_path`, `check_decl`, `check_block_no_value`, and `check_expr_block` are the main AST/HIR fragment checkers in this file.
- `FnCtxt::adjust_fulfillment_errors_for_expr_obligation` remaps trait fulfillment error causes so diagnostics point at expression-level origins instead of less useful normalized obligation spans.
- `FnCallDiagCtxt` owns argument diagnostic state: an `ArgMatchingCtxt`, the `ArgMatrix` errors, and the final `matched_inputs` mapping.
- `ArgMatchingCtxt` provides non-mutating compatibility probes for arbitrary provided/expected argument pairs and computes adjusted provided argument types/spans.
- `ArgsCtxt` stores call metadata and argument-span normalization logic, including macro-aware spans and similar-method suggestions.
- `CallCtxt` stores immutable call context: `FnCtxt`, compatibility diagonal, formal/expected inputs, provided args, variadic/error metadata, call expression, tuple mode, callee expression, and callee type.
- `CallMetadata` identifies diagnostic presentation details: error span, full call span, call identifier, display name (`function`, `method`, `struct`, `enum variant`), and whether the call is a method.
- `FnParam` abstracts either a HIR parameter or a foreign/trait parameter identifier so labels can display a useful parameter name.
- `SuggestionText` and `ArgumentsFormatting` classify final argument suggestions and whether to render them single-line or multiline.

## Control Flow

Deferred checks are short drain-and-process passes. Cast checks temporarily swap `body_id` to the cast's body before checking. Inline asm checks reconstruct an `InlineAsmCtxt` for the enclosing body owner. Repeat-expression checks first resolve the repeat count, skip constants that do not require `Copy`, and then enforce `Copy` only when the count can be greater than one or is generically unknown.

`check_argument_types` begins by registering well-formedness obligations for formal input types and checking unsized argument placement. It then uses the parent expression expectation to speculatively constrain the formal output type and derive more precise expected input types. Tuple-call mode unwraps the single formal tuple parameter into per-argument inputs or emits E0059 when the function trait input is not tuple-like.

Argument checking proceeds along the expected diagonal. Non-closure arguments are checked before closure arguments, with an opportunistic obligation-selection pass before closure checking to improve inference. Each diagonal argument is checked with an `Expectation::rvalue_hint`, coerced to the best known target type, and then equated with the formal type, registering any resulting obligations. Extra C-variadic arguments are type-checked separately and rejected for Rust-side values that require explicit C promotion casts.

If the diagonal or arity fails, `report_arg_errors` constructs `FnCallDiagCtxt`. That context first handles special tuple-wrapping suggestions, verifies that the argument matrix produced at least one error, filters invalid non-E0308 argument errors into standalone diagnostics, handles single incompatible arguments through ordinary type-error reporting, then builds the final aggregate diagnostic with labels, generic mismatch notes, argument-change suggestions, callee definition notes, and confusable-method suggestions.

Declaration and block checking follow normal HIR order. `check_decl` obtains the local type, checks the initializer with either exact equality for explicit `ref` bindings or coercion otherwise, checks the pattern against the local type, overwrites local/pattern types after error types to suppress cascades, and handles `let-else` by requiring the else block to have type `!`. `check_stmt` handles reachability, resets divergence while checking the statement, checks expression statements against `()`, and recombines divergence. `check_expr_block` builds a `CoerceMany` for tail expressions and breaks, checks statements and tail expression, applies forced unit coercion when needed, records the block type, and restores divergence when reachable breaks make the block exit reachable.

## Dependencies

This file is tightly coupled to Rust compiler internals:

- HIR definitions and visitors from `rustc_hir`, including expressions, statements, blocks, literals, paths, parameters, and `Visitor`.
- Type-system structures from `rustc_middle::ty`, including `Ty`, `TypeVisitableExt`, `TypeError`, `DefineOpaqueTypes`, `Unnormalized`, `FnSig`, ADTs, tuples, inference, aliases, and diagnostic formatting.
- Inference and trait selection through `rustc_infer`, `rustc_trait_selection::traits`, `ObligationCtxt`, `SelectionContext`, fulfillment errors, and obligation causes.
- Diagnostic infrastructure from `rustc_errors`, `rustc_span`, and local `crate::errors`.
- Local typeck modules: `coercion::CoerceMany`, `fn_ctxt::arg_matrix`, `gather_locals::Declaration`, `inline_asm::InlineAsmCtxt`, method probing, `Expectation`, `Needs`, `TupleArgumentsFlag`, `Diverges`, `BreakableCtxt`, and `LoweredTy`.

## Integration Points

`checks.rs` extends `FnCtxt`, which is defined in `fn_ctxt/mod.rs`, and relies on the root context for inference context, typeck result writing, locals, deferred work queues, and obligation fulfillment. Its methods are called by the broader HIR type-checking walk when expressions, statements, declarations, blocks, calls, casts, asm, and repeat expressions need to be validated.

Call diagnostics integrate with `arg_matrix.rs` through `ArgMatrix::find_errors`, whose `Error`, `ExpectedIdx`, `ProvidedIdx`, and `Compatibility` outputs drive all higher-level messages. Method-call suggestions integrate with the method probe subsystem, including confusable names and similar candidates. Callee definition labeling reads HIR for local functions, trait items, impl items, foreign items, closures, and fn-like trait predicates. Struct-path checking integrates with `HirTyLowerer::lower_path_for_struct_expr` and writes type-dependent definitions and user type annotations back into typeck results.

Block and declaration checking integrate with coercion state (`CoerceMany`), breakable context tracking (`enclosing_breakables`), divergence tracking, pattern checking, local type storage, and return/semicolon diagnostic helpers from the surrounding type-checking crate.

## Risks

The call diagnostic path is heuristic-heavy and sensitive to inference side effects. `check_argument_types` intentionally persists only the diagonal checks, while `ArgMatchingCtxt::check_compatible` probes other pairings without committing. Accidentally committing inference during diagnostic probing could change type-checking behavior.

Expectation-derived input types are speculative. The file notes that they may be ill-formed or not actually satisfy callee where-bounds, so the code performs an obligation evaluation gate before using them. Changes around this area risk confusing coercion guidance or producing incorrect diagnostics.

Span handling is delicate, especially around macros, Unicode-confusable delimiters, closure call origins, tuple wrapping, and multiline suggestions. Small span changes can affect machine applicability and UI tests.

The repeat-expression `Copy` check deliberately separates structural constant resolution from trait proving so check order does not influence inference. Reordering that logic could reintroduce order-dependent behavior.

Divergence and forced-unit block handling affect both type inference and reachability diagnostics. Mismanaging the `diverges` cell, `may_break`, or `DivergingBlockBehavior` can produce wrong block types or duplicate/suppressed unreachable-code messages.

## Test and Build Signals

Useful validation signals include Rust compiler UI tests for function call arity and type mismatches, method-call diagnostics, tuple argument wrapping, C variadic argument promotion errors, generic parameter mismatch labels, closure argument inference notes, confusable/similar method suggestions, block tail coercion, missing semicolon diagnostics, `let-else` divergence, unsized function parameters, repeat-expression `Copy`, inline asm validation, and cast validation.

Because this file is diagnostic-heavy, expected stderr/UI output is a primary signal in addition to successful compiler build checks. Changes to `check_argument_types`, `FnCallDiagCtxt`, `ArgMatchingCtxt`, or span normalization should be expected to require many targeted UI test updates if behavior intentionally changes.
