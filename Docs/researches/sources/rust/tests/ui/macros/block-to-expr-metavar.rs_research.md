# Research: sources/rust/tests/ui/macros/block-to-expr-metavar.rs

## Purpose
Covers macro parsing, expansion, hygiene, builtin macro behavior, or cross-crate macro integration in a UI test. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `block to expr metavar`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; macros `m_expr`, `m_block`; consts `_CURRENT`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with macro parsing/expansion, hygiene, and span propagation.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
directives: check-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: A test case where a `block` fragment specifier is interpreted as an `expr` | fragment specifier. It's an interesting case for the handling of invisible | delimiters..
- Macro calls present: `macro_rules`, `m_expr`, `m_block`.
