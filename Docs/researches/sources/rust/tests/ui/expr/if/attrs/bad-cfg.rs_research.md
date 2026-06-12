# Research: sources/rust/tests/ui/expr/if/attrs/bad-cfg.rs

## Purpose
`sources/rust/tests/ui/expr/if/attrs/bad-cfg.rs` is a rustc UI-test source focused on expression semantics for blocks, if expressions, compound assignment, copying, and control-flow typing. The file is driven by compiletest directives and embedded source expectations; it has 5 lines and 120 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Crate attributes: `#![feature(stmt_expr_attributes)]`.
- Declared Rust items: `fn main`.
- Item-kind counts: `fn`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Branching is explicit through `match` or `if`, so the test can verify variant selection, expression typing, or diagnostic span placement across arms/branches.
- Inline diagnostics expected by compiletest: `let _ = #[cfg(false)] if true {}; //~ ERROR removing an expression`.

## Dependencies
- Unstable features enabled or expected: `stmt_expr_attributes`.

## Integration Points
- Belongs to `tests/ui/expr`, so it integrates with rustc compiletest as a focused regression or behavior check for expression semantics for blocks, if expressions, compound assignment, copying, and control-flow typing.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches expression typing/lowering, diverging expressions, branch coercions, evaluation order, and diagnostic recovery for expression forms.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `1`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
