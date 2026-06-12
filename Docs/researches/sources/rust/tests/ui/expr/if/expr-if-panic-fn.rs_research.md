# Research: sources/rust/tests/ui/expr/if/expr-if-panic-fn.rs

## Purpose
`sources/rust/tests/ui/expr/if/expr-if-panic-fn.rs` is a rustc UI-test source focused on expression semantics for blocks, if expressions, compound assignment, copying, and control-flow typing. The file is driven by compiletest directives and embedded source expectations; it has 20 lines and 221 bytes. Harness outcome directives visible in the source: `run-fail`.

## Important APIs/Data Structures
- Test directives: `run-fail`, `error-pattern:explicit panic`, `needs-subprocess`.
- Declared Rust items: `fn f`, `fn g`, `fn main`.
- Item-kind counts: `fn`=3.
- Macro calls visible in the test include `panic!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Branching is explicit through `match` or `if`, so the test can verify variant selection, expression typing, or diagnostic span placement across arms/branches.
- Inline diagnostics expected by compiletest: `//@ error-pattern:explicit panic`.

## Dependencies
- The file relies only on the Rust test harness and standard prelude/core behavior visible in the source; no auxiliary files are consulted for this report.

## Integration Points
- Belongs to `tests/ui/expr`, so it integrates with rustc compiletest as a focused regression or behavior check for expression semantics for blocks, if expressions, compound assignment, copying, and control-flow typing.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches expression typing/lowering, diverging expressions, branch coercions, evaluation order, and diagnostic recovery for expression forms.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.

## Test/Build Signals
- Compiletest directives found: `run-fail`, `error-pattern:explicit panic`, `needs-subprocess`.
- Embedded diagnostic annotations: `1`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
