# Research: sources/rust/compiler/rustc_mir_transform/src/errors.rs

## Purpose
`errors.rs` centralizes diagnostic and subdiagnostic definitions used by MIR transform passes and lints. It contains derived diagnostics, hand-written `Diagnostic` implementations, lint diagnostic payloads, and suggestion helpers for recursion, packed references, MIR pass names, assert lints, FFI unwind calls, function item references, unused variables/assignments, must-not-suspend analysis, and force inlining failures.

## Important APIs and Data Structures
- Derived `Diagnostic` types include `UnconditionalRecursion`, `InvalidForceInline`, `ConstMutate`, `UnalignedPackedRef`, `UnknownPassName`, `ValidPassNames`, `AsmUnwindCall`, `FfiUnwindCall`, `FnItemRef`, unused-variable diagnostics, and `ForceInlineFailure`.
- `AssertLint<P>` implements `Diagnostic` manually so `AssertKind<P>` can be converted into a label at emission time.
- `AssertLintKind` maps MIR assert lint categories to `ARITHMETIC_OVERFLOW` and `UNCONDITIONAL_PANIC`.
- `UnusedAssignOverwrite`, `UnusedVariableStringInterp`, and `MustNotSupend` implement custom `Subdiagnostic` or `Diagnostic` behavior.
- `ForceInlineJustification` adds the note explaining the symbol reason attached to `#[rustc_force_inline]`.

## Control Flow
This file has no pass-level control flow. Its logic executes when another pass or lint constructs one of these payloads and passes it to `emit_err` or `emit_node_span_lint`. The hand-written implementations build `Diag` values, add span labels, notes, suggestions, and diagnostic arguments.

## Dependencies
The module depends on `rustc_errors` diagnostic builders, `rustc_macros` derive support, MIR `AssertKind`, `TyCtxt` for `def_path_str`, lint definitions from `rustc_session`, and span/identifier symbols from `rustc_span`.

## Integration Points
Within the listed files, `ffi_unwind_calls.rs` emits `AsmUnwindCall` and `FfiUnwindCall`, `function_item_references.rs` emits `FnItemRef`, and `inline.rs` emits `ForceInlineFailure` and `ForceInlineJustification`. Other MIR transform files use the remaining diagnostics for pass-management, lints, recursion checks, packed refs, and suspend-point checks.

## Risks
Diagnostic correctness risks include wrong primary spans, suggestions with incorrect applicability, and message arguments not being supplied. `MustNotSupend` is intentionally hand-written because it needs `TyCtxt::def_path_str`; the struct name appears misspelled but is internally consistent. Suggestions that modify source text, especially unused-variable and function-pointer casts, need careful span handling around macros.

## Test and Build Signals
Compile-fail and UI tests are the main signal because diagnostics are user-facing. Tests should assert emitted messages, labels, notes, suggestions, applicability, and macro hygiene behavior. A build failure in this file usually indicates stale diagnostic attribute syntax, missing fluent arguments, or changed lint/diagnostic APIs.
