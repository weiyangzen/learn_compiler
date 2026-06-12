# Research: sources/rust/tests/ui/macros/macros-nonfatal-errors.rs

## Purpose
This UI test covers `macros-nonfatal-errors` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: test that errors in a (selection) of macros don't kill compilation; immediately, so that we get more errors listed at a time..

## Important APIs/Data Structures
- Custom macro invocations: `llvm_asm`.
- Built-in or standard macros exercised: `asm`, `env`, `format`, `include`, `include_bytes`, `include_str`, `option_env`, `trace_macros`.
- Function contexts: `assert_impls_default`, `main`.
- Named items/types: `AttrOnInnerExpression`, `DefaultHasFields`, `DefaultInnerAttrStruct`, `DefaultInnerAttrTupleStruct`, `DefaultOuterAttrEnum`, `DefaultOuterAttrStruct`, `ExtraDeriveTokens`, `ManyDefaultAttrs`, `MultipleDefaults`, `NoDeclaredDefault`, ...`.
- Attributes/directives include `feature(trace_macros)`, `feature(stmt_expr_attributes)`, `derive(Default)`, `default`, `derive(Default)`, `derive(Default)`, `default`, `derive(Default)`, `default`, `default`, ...`.

## Control Flow
- Macro invocations such as `asm`, `env`, `format`, `include`, `include_bytes`, `include_str`, `llvm_asm`, `option_env`, ...` drive expansion and diagnostic generation.
- The function item(s) `assert_impls_default`, `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- `use` imports: `std::arch::asm`.
- Include-style paths in source: `i'd be quite surprised if a file with this name existed`, `i'd be quite surprised if a file with this name existed`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Format machinery changes can alter both expansion temporaries and parser diagnostics.
- Relative path and expansion-context changes can break include/module resolution.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
