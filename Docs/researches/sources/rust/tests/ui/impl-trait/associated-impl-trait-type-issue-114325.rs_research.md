# Research: sources/rust/tests/ui/impl-trait/associated-impl-trait-type-issue-114325.rs

## Purpose
This is a non-regression test for issue #114325: an "unexpected unsized tail" ICE happened during codegen, and was fixed by MIR drop tracking #107421. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `build-pass`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Body`, `NewActor`; structs `RuntimeRef`, `ActorFuture`; type aliases `WriteFuture`, `RuntimeAccess`; functions `main`, `http_actor`, `respond`, `write_message`, `actor_fn`, `spawn_local`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `4` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![feature(impl_trait_in_assoc_type)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `vec!`.

## Dependencies
- notable `use` paths include `std::future::Future`
- unstable feature gates: `impl_trait_in_assoc_type`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ edition: 2021`, `//@ build-pass: ICEd during codegen.`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `55` line(s), `6` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).
