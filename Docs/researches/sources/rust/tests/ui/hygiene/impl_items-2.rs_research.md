# Research: sources/rust/tests/ui/hygiene/impl_items-2.rs

## Purpose
Check that we error on multiple impl items that resolve to the same trait item. It belongs to the `macro and name-resolution hygiene` cluster and exercises syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait`; structs `Type`; functions `foo`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `3` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(decl_macro)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `trait_impl!`.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- unstable feature gates: `decl_macro`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR duplicate definitions with name \`foo\`: [E0201]`.
- Local metrics: `26` line(s), `2` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).
