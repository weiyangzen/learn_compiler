# Research: sources/rust/compiler/rustc_ast_lowering/src/errors.rs

## Purpose

This file defines structured diagnostics and subdiagnostics emitted by `rustc_ast_lowering`. It centralizes diagnostic metadata for lowering-time syntax, desugaring, pattern, inline assembly, generic-argument, coroutine, delegation, and format-adjacent errors. The file contains declarations only; diagnostic behavior is driven by `#[derive(Diagnostic)]`, `#[derive(Subdiagnostic)]`, and field attributes.

## Important APIs/data structures

- `GenericTypeWithParentheses` and `UseAngleBrackets` diagnose parenthesized type parameters outside `Fn` traits.
- `InvalidAbi` and `InvalidAbiSuggestion` report invalid ABI strings and optional close matches.
- `AssocTyParentheses` and `AssocTyParenthesesSub` diagnose parenthesized generic args in associated type constraints.
- `MisplacedImplTrait`, `MisplacedAssocTyBinding`, `GenericParamDefaultInBinder`, and async-bound diagnostics cover illegal type/generic syntax positions.
- `AwaitOnlyInAsyncFnAndBlocks`, `CoroutineTooManyParameters`, `ClosureCannotBeStatic`, `MoveExprOnlyInPlainClosures`, `AsyncCoroutinesNotSupported`, and `YieldInClosure` support expression and closure lowering.
- Inline assembly diagnostics include `InlineAsmUnsupportedTarget`, `AttSyntaxOnlyX86`, `AbiSpecifiedMultipleTimes`, `ClobberAbiNotSupported`, `InvalidAbiClobberAbi`, `InvalidRegister`, `InvalidRegisterClass`, template modifier errors, and register conflict errors.
- Pattern diagnostics include `SubTupleBinding`, `ExtraDoubleDot`, `MisplacedDoubleDot`, `MatchArmWithNoBody`, `NeverPatternWithBody`, `NeverPatternWithGuard`, `ArbitraryExpressionInPattern`, and `InclusiveRangeWithNoEnd`.
- `BadReturnTypeNotation` and `RTNSuggestion` model several return type notation errors.
- `InvalidLegacyConstGenericArg` and `UseConstGenericArg` provide a multipart suggestion for migrating legacy const-generic call args.
- `UnresolvedDelegationCallee` and `CycleInDelegationSignatureResolution` are delegation-specific errors.

## Control flow

There is no runtime control flow in this file beyond enum variant selection. Consumers construct the appropriate diagnostic struct or enum variant with spans and context values, then pass it to the diagnostic context. Macro-derived implementations convert fields and attributes into emitted messages, labels, notes, helps, and suggestions.

Subdiagnostic enums encode branch-specific output. For example, `AssocTyParenthesesSub` chooses either removal of empty parentheses or replacement with angle brackets, and `InvalidAsmTemplateModifierRegClassSub` chooses whether to list supported modifiers or state that none are supported.

## Dependencies

The file depends on `rustc_errors` for diagnostic derive support, error code imports, `DiagArgFromDisplay`, and `DiagSymbolList`; `rustc_macros` for `Diagnostic` and `Subdiagnostic`; and `rustc_span` for `Span`, `Ident`, and `Symbol`. Diagnostic strings are embedded in attributes and may reference fields using the compiler diagnostic attribute format.

## Integration points

Expression lowering imports and emits several definitions from this file, including await/yield/closure/move-expression/destructuring/range/match-arm diagnostics. Other lowering modules use the inline assembly, pattern, item, generic, path, and delegation diagnostics. The structs are part of the typed diagnostics contract between lowering code and the compiler diagnostic infrastructure.

## Risks

- Field names referenced in diagnostic attributes must match struct fields exactly; mismatches break derive expansion or diagnostics.
- Applicability values must be conservative. Several suggestions are `maybe-incorrect`, while others are `machine-applicable`; incorrect classification can affect automated fixes.
- Diagnostic spans often distinguish primary spans, labels, multipart suggestion spans, and notes. Wrong span placement can degrade user-facing compiler output.
- Error code assignments such as `E0214`, `E0703`, `E0562`, `E0728`, `E0628`, `E0697`, `E0472`, and `E0727` are externally visible and should not be changed casually.
- Some diagnostics include optional labels or suggestions; consumers must provide `None` when no valid suggestion exists.

## Test/build signals

Primary signals are compiler UI tests that assert diagnostic messages, labels, suggestions, and error codes. Build-time derive expansion catches many structural mistakes. Relevant test areas include AST lowering errors for expressions, patterns, inline assembly, const generics, return type notation, closures/coroutines, and delegation callee resolution.
