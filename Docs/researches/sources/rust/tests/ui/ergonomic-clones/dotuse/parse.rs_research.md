# Research: sources/rust/tests/ui/ergonomic-clones/dotuse/parse.rs

## Purpose
`sources/rust/tests/ui/ergonomic-clones/dotuse/parse.rs` is a rustc UI-test source focused on the ergonomic_clones feature in async blocks, closures, and dot-use expressions. The file is driven by compiletest directives and embedded source expectations; it has 39 lines and 798 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Crate attributes: `#![feature(ergonomic_clones)]`, `#![allow(incomplete_features)]`.
- Declared Rust items: `fn parse1`, `fn parse2`, `fn parse3`, `fn parse4`, `fn parse5`, `fn parse6`, `fn parse7`, `fn main`.
- Item-kind counts: `fn`=8.
- Macro calls visible in the test include `use!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `//~^ ERROR: expected one of \`.\`, \`;\`, \`?\`, \`}\`, or an operator, found \`!\``; `//~^ ERROR: expected one of \`.\`, \`;\`, \`?\`, \`}\`, or an operator, found \`!\``; `//~^ ERROR: expected one of \`.\`, \`;\`, \`?\`, \`}\`, or an operator, found \`2\``; `//~^ ERROR: expected one of \`.\`, \`;\`, \`?\`, \`}\`, or an operator, found \`2\``; `//~^ ERROR: incorrect use of \`use\``; `//~^ ERROR: expected function, found \`{integer}\` [E0618]`; `//~^ ERROR: expected one of \`.\`, \`;\`, \`?\`, \`}\`, or an operator, found \`{\``.

## Dependencies
- Unstable features enabled or expected: `ergonomic_clones`.

## Integration Points
- Belongs to `tests/ui/ergonomic-clones`, so it integrates with rustc compiletest as a focused regression or behavior check for the ergonomic_clones feature in async blocks, closures, and dot-use expressions.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches closure capture analysis, async lowering, method-call lowering, feature gating, and borrow checking around implicit clone insertion.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `7`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
