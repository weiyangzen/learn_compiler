# Research: sources/rust/tests/ui/typeck/issue-90027-async-fn-return-suggestion.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are async lowering, diagnostic suggestions. It is tied to regression issue(s) #90027.

## Important APIs/Data Structures
- Important declarations include `fn hello` at line 4; `fn world` at line 9; `fn suggest_await_in_async_fn_return` at line 14; `fn main` at line 22.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
UI-test directives `@ edition:2018`, `@ dont-require-annotations: SUGGESTION`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ edition:2018`; `@ dont-require-annotations: SUGGESTION`.
- Inline diagnostic signal: error=3, help=3, suggestion=1.
- Representative annotations: help at line 4 (`try adding a return type`); error at line 6 (`[E0308]`); error at line 11 (`[E0308]`); error at line 16 (`mismatched types [E0308]`); help at line 17 (`consider `await`ing on the `Future``); help at line 18 (`consider using a semicolon here`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
