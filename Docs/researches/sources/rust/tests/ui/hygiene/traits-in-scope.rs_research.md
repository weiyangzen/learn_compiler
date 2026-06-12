# Research: sources/rust/tests/ui/hygiene/traits-in-scope.rs

## Purpose
Macros with def-site hygiene still bring traits into scope. It is not clear whether this is desirable behavior or not. It is also not clear how to prevent it if it is not desirable. It belongs to the `macro and name-resolution hygiene` cluster and exercises syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution. The compiletest mode is `check-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait1`, `Trait2`, `Trait3`, `Trait4`, `Alias`; functions `simple_import`, `renamed_import`, `underscore_import`, `trait_alias`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `4` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(decl_macro)]`, `#![feature(trait_alias)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `m1!`, `m2!`, `m3!`, `m4!`.

## Dependencies
- notable `use` paths include `traits::Trait1`, `traits::Trait2 as Alias`, `traits::Trait3 as _`
- unstable feature gates: `decl_macro`, `trait_alias`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution.

## Risks
- Compiler changes around syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ check-pass`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `53` line(s), `5` function(s), `5` trait(s), `0` impl block(s), and `0` macro definition(s).
