# Research: sources/rust/tests/ui/loop-match/suggest-const-item.rs

## Purpose
Covers parser/lowering/type-checking behavior for loop-match constructs, breaks, continues, constants, and unsupported forms. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `suggest const item`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `const_fn`, `suggest_const_block`, `g`, `f`, `h`, `p`, `q`, `r`; structs `S`; traits `T`, `T2`, `Trait`; consts `fn`, `N`, `M`, `L`, `SIZE_OF`, `X`, `Y`; 4 impl block(s); lint attributes `allow(incomplete_features)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
Execution or checking centers on functions such as `const_fn`, `suggest_const_block`, `g`, `f`, `h`, `p`; many are compile-time fixtures rather than production entry points. Notable flow constructs include loop expressions, `for` loops, `match` expressions, `break` control flow, `continue` control flow, `panic!` calls, `unsafe` blocks or items.

## Dependencies
feature gates or feature-like attributes `loop_match`, `generic_const_items`, `feature`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with HIR/MIR control-flow analysis and borrow/type checking.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Unsafe constructs are intentional fixtures; simplifying them may remove the lint or codegen condition under test. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=8.

## Source-Derived Notes
- Lint/topic tokens seen in source: `incomplete_features`.
- Macro calls present: `panic`.
