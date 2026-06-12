# Research: sources/rust/tests/ui/enum/assoc-fn-call-on-variant.rs

## Purpose
`sources/rust/tests/ui/enum/assoc-fn-call-on-variant.rs` is a rustc UI-test source focused on enum syntax, variant construction, matching, casts, namespace behavior, and representation diagnostics. The file is driven by compiletest directives and embedded source expectations; it has 17 lines and 231 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `edition:2015`.
- Item attributes include `#[derive(Default)]`, `#[default]`.
- Declared Rust items: `enum E`, `impl E`, `fn f`, `fn main`.
- Item-kind counts: `enum`=1, `fn`=2, `impl`=1.
- `E` variants include `A`, `B`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Inline diagnostics expected by compiletest: `E::A::f(); //~ ERROR cannot find module \`A\` in \`E\``; `//~^ NOTE: \`A\` is a variant, not a module`.

## Dependencies
- The file relies only on the Rust test harness and standard prelude/core behavior visible in the source; no auxiliary files are consulted for this report.

## Integration Points
- Belongs to `tests/ui/enum`, so it integrates with rustc compiletest as a focused regression or behavior check for enum syntax, variant construction, matching, casts, namespace behavior, and representation diagnostics.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches enum item lowering, variant namespace resolution, pattern/constructor checking, cast rules, representation sizing, and exhaustiveness diagnostics.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.
- Edition and async lowering can affect parsing/capture behavior, so edition directives must stay aligned with the syntax being exercised.

## Test/Build Signals
- Compiletest directives found: `edition:2015`.
- Embedded diagnostic annotations: `2`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
