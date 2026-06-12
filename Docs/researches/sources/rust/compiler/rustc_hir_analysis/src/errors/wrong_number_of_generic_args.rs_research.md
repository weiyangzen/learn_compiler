# Research: sources/rust/compiler/rustc_hir_analysis/src/errors/wrong_number_of_generic_args.rs

## Purpose

`wrong_number_of_generic_args.rs` builds the E0107 diagnostic for paths that provide too many or too few lifetime, type, or const generic arguments. It turns argument-count metadata from HIR type lowering into user-facing labels, notes, and structured suggestions, including fixes for missing arguments, removing excess arguments, moving turbofish arguments from associated functions to traits, and replacing excess generic arguments with associated type bindings.

## Important APIs and Data Structures

- `WrongNumberOfGenericArgs<'a, 'tcx>` carries the full diagnostic context: `TyCtxt`, the offending `hir::PathSegment`, expected `ty::Generics`, provided `hir::GenericArgs`, `DefId`, offsets into parameters/arguments, and the classified error kind.
- `AngleBrackets` distinguishes missing angle brackets, implied/elided arguments, and explicitly available brackets. This drives where insertion or removal suggestions attach.
- `GenericArgsInfo` classifies missing/excess lifetimes versus missing/excess type or const arguments. Type/const variants also track default parameter counts, lifetime-argument offsets, and whether synthetic `impl Trait` parameters were explicitly supplied.
- The `Diagnostic` implementation for `WrongNumberOfGenericArgs` is the public integration point used by lowering code to emit E0107.
- Helper methods compute expected/provided counts, choose diagnostic quantifiers (`at least`, `at most`), build placeholder suggestions from visible lifetime/type/const parameter names, discover unbound associated types, and add definition notes.

## Control Flow

Construction via `new` classifies bracket availability by inspecting `gen_args.span_ext()` and whether the argument list is empty. Count helpers then derive the number of supplied, expected, missing, or redundant arguments from `GenericArgsInfo`, `params_offset`, and `args_offset`.

Emission starts in `into_diag`: create the base E0107 message, attach the offending path segment span, call `notify` for expected/supplied labels, call `suggest` for edits, call `show_definition` for the definition-site note, and finally add the synthetic-parameter note when applicable. `suggest` branches on `AngleBrackets`; missing or implied brackets call the add-argument path, while available brackets choose either add-argument or remove/move-excess suggestions.

Missing lifetime suggestions first try to reuse an already-written lifetime, then inspect enclosing HIR parents for in-scope explicit lifetimes, function elision contexts where `'_` is appropriate, or const/static contexts where `'static` is appropriate. Missing type/const suggestions prefer `_` when a method-call turbofish or function input can infer the parameter; otherwise they use parameter names. Excess suggestions compute spans for redundant lifetime or type/const arguments, optionally replace excess arguments with associated type bindings for trait objects, or remove the entire generic argument list.

## Dependencies

The file depends on `rustc_errors` for diagnostics, applicability, multispans, and pluralization; `rustc_hir` for paths, generic args, HIR parent inspection, and syntax classification; `rustc_middle::ty` for generics and associated items; `rustc_span` spans and `DefId`; and tracing for debug instrumentation.

## Integration Points

`hir_ty_lowering/generics.rs` creates this diagnostic when `check_generic_arg_count` detects a lifetime or type/const count mismatch. Associated-item and trait-object lowering benefit from its trait-specific suggestions, especially unbound associated types and associated-function turbofish relocation. The diagnostic also queries HIR parents and definition metadata through `TyCtxt`, so it is tightly coupled to lowering-time context rather than being a standalone formatter.

## Risks

Offsets are subtle: lifetime arguments precede type and const arguments, `Self` may be present in generics but not user-written arguments, and default or synthetic parameters change expected counts. Bad span arithmetic can produce overlapping or empty suggestions, especially around implied lifetimes, derive expansions, parenthesized generic args, or macro contexts. Suggesting associated type bindings in trait impl headers is intentionally suppressed because the syntactic replacement can be invalid there.

## Test and Build Signals

Relevant signals are UI tests for E0107 and suggestions around missing lifetimes, defaulted type/const parameters, synthetic `impl Trait` generics, trait associated type bindings, method-call turbofish movement, and parenthesized `Fn` syntax. Build signals include successful compilation of `rustc_hir_analysis` and diagnostics tests verifying labels, notes, applicability, and span stability.
