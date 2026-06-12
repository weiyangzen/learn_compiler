# Research: sources/rust/tests/ui/impl-trait/captured-invalid-lifetime.rs

## Purpose
This uses edition 2024 for new lifetime capture rules. The problem here is that the presence of the opaque which captures all lifetimes in scope means that the duplicated `'a` (which I'll call the dupe) is considered to be *early-bound* since it shows up in the output but not the inputs. This is paired with the fact that we were previously setting the name of the dupe to `'_` in the generic param definition, which means that the identity args for the function were `['a#0, '_#1]` even though the lifetime. It belongs to the ``impl Trait` behavior` cluster and exercises opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of structs `Foo`; functions `pass`, `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `1` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around opaque type capture, hidden type inference, lifetime bounds, method resolution, and diagnostics can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Opaque type tests can regress through hidden-type inference, capture-set computation, or reveal mode changes.

## Test and Build Signals
- Compiletest directives present: `//@ edition: 2024`.
- Expected diagnostics include: `ERROR lifetime name \`'a\` shadows a lifetime name that is already in scope`.
- Local metrics: `19` line(s), `2` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
