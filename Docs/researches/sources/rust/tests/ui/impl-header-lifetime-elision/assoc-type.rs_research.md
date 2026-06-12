# Research: sources/rust/tests/ui/impl-header-lifetime-elision/assoc-type.rs

## Purpose
Test that we do not yet support elision in associated types, even when there is just one name we could take from the impl header. It belongs to the `impl-header lifetime elision` cluster and exercises elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `MyTrait`, `OtherTrait`; type aliases `Output`; functions `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `4` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).
- Crate/item attributes steer the test through `#![allow(warnings)]`.

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `4` expected diagnostic annotation(s) mark the spans that must be rejected.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around elided and placeholder lifetimes in inherent impls, trait impls, paths, references, and dyn trait headers can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR missing lifetime in associated type`; `ERROR \`'_\` cannot be used here`.
- Local metrics: `38` line(s), `1` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).
