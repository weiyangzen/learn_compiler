# Research: sources/rust/tests/ui/macros/restricted-shadowing-legacy.rs

## Purpose
This UI test covers `restricted-shadowing-legacy` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: `N` - number of combination, from 0 to 4*4*4=64; `Outer < Invoc` means that expansion that produced macro definition `Outer`.

## Important APIs/Data Structures
- Local macros: `gen_gen_inner_invoc`, `gen_gen_outer_inner`, `gen_inner`, `gen_inner_gen_invoc`, `gen_inner_invoc`, `gen_invoc`, `gen_outer`, `gen_outer_gen_inner`, `gen_outer_inner`, `include`, `m`.
- Custom macro invocations: `gen_gen_inner_invoc`, `gen_gen_outer_inner`, `gen_inner`, `gen_inner_gen_invoc`, `gen_inner_invoc`, `gen_invoc`, `gen_outer`, `gen_outer_gen_inner`, `gen_outer_inner`, `m`.
- Built-in or standard macros exercised: `include`.
- Function contexts: `check1`, `check10`, `check13`, `check17`, `check22`, `check33`, `check34`, `check35`, `check36`, `check39`, ...`.
- Named items/types: `Right`.
- Attributes/directives include `feature(decl_macro, rustc_attrs)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `gen_gen_inner_invoc`, `gen_gen_outer_inner`, `gen_inner`, `gen_inner_gen_invoc`, `gen_inner_invoc`, `gen_invoc`, `gen_outer`, `gen_outer_gen_inner`, ...` drive expansion and diagnostic generation.
- The function item(s) `check1`, `check10`, `check13`, `check17`, `check22`, ...` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Relative path and expansion-context changes can break include/module resolution.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
