# Research: sources/rust/tests/ui/illegal-sized-bound/mutability-mismatch.rs

## Purpose
This file is a diagnostic UI test Rust UI test for illegal sized-bound diagnostics. It belongs to the `illegal sized-bound diagnostics` cluster and exercises `Sized` bound placement, mutability-sensitive suggestions, and parser/type-checker recovery. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `MutTrait`, `Trait`; structs `MutType`, `Type`; functions `function`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `2` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `4` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with `Sized` bound placement, mutability-sensitive suggestions, and parser/type-checker recovery.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around `Sized` bound placement, mutability-sensitive suggestions, and parser/type-checker recovery can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR the \`function\` method cannot be invoked on \`&dyn MutTrait\``; `HELP you need \`&mut dyn MutTrait\` instead of \`&dyn MutTrait\``; `ERROR the \`function\` method cannot be invoked on \`&mut dyn Trait\``; `HELP you need \`&dyn Trait\` instead of \`&mut dyn Trait\``.
- Local metrics: `32` line(s), `2` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).
