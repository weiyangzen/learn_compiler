# Research: sources/rust/tests/ui/lint/unused-features/unused-language-features.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `unused language features`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
macros `use_asm_unwind`; lint attributes `deny(unused_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
The file is organized around macro definitions such as `use_asm_unwind` and their expansion sites. Notable flow constructs include `if`/`else` branches, `unsafe` blocks or items, inline assembly.

## Dependencies
feature gates or feature-like attributes `coroutines`, `coroutine_clone`, `stmt_expr_attributes`, `asm_unwind`, `feature`, `negative_impls`, `never_type`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Unsafe constructs are intentional fixtures; simplifying them may remove the lint or codegen condition under test. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=5.

## Source-Derived Notes
- Notable comments: Unused language features | Enabled via cfg_attr, unused | Not enabled via cfg_attr, so should not warn even if unused.
- Lint/topic tokens seen in source: `unused`, `unused_features`, `even`.
- Macro calls present: `macro_rules`, `asm`.
