# Research: sources/rust/compiler/rustc_hir_typeck/src/naked_functions.rs

## Purpose

This file validates Rust naked functions during HIR type checking. A naked function is expected to have only trivial parameter bindings, not use those parameters in its body, and contain exactly one `naked_asm!` inline assembly statement. The module emits targeted diagnostics when those constraints are violated.

The public entry point is `typeck_naked_fn(tcx, def_id, body)`, which assumes the local function has a `#[naked]` attribute and then runs three independent checks: parameter patterns, parameter use, and assembly-body shape.

## Important APIs and Data Structures

- `typeck_naked_fn<'tcx>(tcx: TyCtxt<'tcx>, def_id: LocalDefId, body: &'tcx hir::Body<'tcx>)` orchestrates all validation.
- `check_no_patterns(tcx, params)` rejects nontrivial function parameter patterns. Only `_` and plain by-value bindings without subpatterns are accepted.
- `check_no_parameters_use(tcx, body)` collects HIR IDs for all parameter bindings and walks the body to reject expression paths that refer to them.
- `CheckParameters` is a `Visitor` that emits `ParamsNotAllowed` on use of any collected parameter HIR ID.
- `check_asm(tcx, def_id, body)` verifies that the body contains one relevant item and that the item is `naked_asm!` or an existing error expression.
- `CheckInlineAssembly` is a `Visitor` that classifies statements and expressions into `ItemKind`.
- `ItemKind` has four categories: `NakedAsm`, `InlineAsm`, `NonAsm`, and `Err`.

Diagnostics are imported from `crate::errors`: `NoPatterns`, `ParamsNotAllowed`, `NakedFunctionsMustNakedAsm`, and `NakedFunctionsAsmBlock`.

## Control Flow

`typeck_naked_fn` begins with a debug assertion that the function has a `Naked` attribute. It then calls:

1. `check_no_patterns`, which loops over `body.params` and accepts only wildcard patterns or simple `BindingMode::NONE` bindings. Any destructuring, ref/mut binding mode, or subpattern emits `NoPatterns`.
2. `check_no_parameters_use`, which uses `each_binding` on parameter patterns to collect binding HIR IDs into `HirIdSet`, then visits the body. Whenever `CheckParameters::visit_expr` finds a resolved local path whose HIR ID is a parameter, it emits `ParamsNotAllowed` and stops walking that expression.
3. `check_asm`, which walks the body with `CheckInlineAssembly` and classifies top-level body content. If the collected item list is exactly one `NakedAsm` or exactly one `Err`, the body is accepted for this check.

When `check_asm` sees an invalid item list, it scans the collected classifications:

- A second `naked_asm!` span is recorded in `multiple_asms` and forces a body-shape error.
- A regular `asm!` emits `NakedFunctionsMustNakedAsm` and marks that an error already exists.
- A non-assembly expression or `let` statement is recorded in `non_asms` and forces a body-shape error.
- An `Err` item suppresses extra noise when the only other issue is an already-reported parse or lowering error.

Finally, `NakedFunctionsAsmBlock` is emitted at the function definition span when a structural naked-function body error must be shown, carrying spans for multiple assembly blocks and non-assembly items.

`CheckInlineAssembly::check_expr` treats most expression kinds as `NonAsm`, classifies `ExprKind::InlineAsm` by its `AsmMacro`, recursively walks `DropTemps` and `Block`, and records `Err` for `ExprKind::Err`. A `GlobalAsm` expression in this position is considered impossible and triggers `span_bug!`.

## Dependencies

This module depends on:

- HIR definitions and traversal from `rustc_hir`, including `Body`, `Param`, `PatKind`, `ExprKind`, `StmtKind`, `QPath`, `Visitor`, `intravisit`, `HirIdSet`, and `find_attr!`.
- `TyCtxt` for diagnostic emission and span lookup.
- `LocalDefId` to identify the checked naked function.
- `Span` and `span_bug!` for reporting and internal consistency checks.
- `rustc_ast::AsmMacro` to distinguish `asm!`, `naked_asm!`, and impossible `global_asm!`.
- Local diagnostic structs from `crate::errors`.

## Integration Points

The function is intended to be called by the type-checking pipeline for functions already known to be marked `#[naked]`. It does not discover naked functions itself; it validates the HIR body it receives.

The checks integrate with normal diagnostic emission through `tcx.dcx().emit_err(...)`. The emitted errors are specific to naked functions and are designed to avoid redundant follow-up errors when the body already contains `ExprKind::Err`.

The body-shape visitor intentionally ignores nested item statements (`StmtKind::Item`) and recursively unwraps `Block` and `DropTemps` expressions. This makes the validation focus on executable body content while still seeing assembly nested in blocks produced by lowering.

## Risks

The validation is whitelist/blacklist sensitive to `ExprKind`. New HIR expression kinds must be categorized deliberately; otherwise a new kind could either be rejected too broadly or accidentally bypass naked-function restrictions.

The parameter-use check detects direct resolved local path usage. If lowering introduces new ways to refer to parameters, this visitor would need updating to keep the "parameters may not actually be used" guarantee.

Error-noise suppression in `check_asm` is subtle. The special case allowing a single assembly block plus one or more existing errors is meant to support patterns like `compile_error!`, but changing the item classification could reintroduce duplicate diagnostics or hide useful body-shape errors.

The `GlobalAsm` arm assumes HIR invariants make it unreachable in this expression position. If upstream lowering changes that invariant, this code will ICE through `span_bug!` rather than emit a recoverable diagnostic.

## Test and Build Signals

Useful tests are UI diagnostics for naked functions with destructuring parameters, ref/mut parameter patterns, parameter usage in the body, empty bodies, multiple `naked_asm!` blocks, regular `asm!` instead of `naked_asm!`, non-assembly statements or expressions, and bodies containing prior error expressions.

Build signals include successful compilation of `rustc_hir_typeck` after any `ExprKind` or HIR visitor changes. Diagnostic snapshots should verify that `NoPatterns`, `ParamsNotAllowed`, `NakedFunctionsMustNakedAsm`, and `NakedFunctionsAsmBlock` are emitted at the intended spans and that existing-error suppression still limits redundant output.
