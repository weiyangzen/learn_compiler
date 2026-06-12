# Research: sources/rust/tests/ui/hygiene/cross-crate-glob-hygiene.rs

## Purpose
Check that globs cannot import hygienic identifiers from a macro expansion in another crate. `my_struct` is a `macro_rules` macro, so the struct it defines is only not imported because `my_struct` is defined by a macros 2.0 macro. It belongs to the `macro and name-resolution hygiene` cluster and exercises syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of functions `main`.
- Language constructs counted in the file include `0` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Macro expansion is part of the flow; notable invocation names include `my_struct!`.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.
- Compiletest first builds the declared auxiliary crate(s), then compiles this file against those exported names or macros.

## Dependencies
- auxiliary crate(s) from directives: `use_by_macro.rs`
- explicit `extern crate` imports: `use_by_macro`
- notable `use` paths include `use_by_macro::*`, `m::*`

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution.
- Its integration contract includes the named auxiliary crate(s), so exported macro hygiene or item identity across crate boundaries is part of the test surface.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around syntax contexts, `$crate`, macro expansion, privacy, preludes, labels, fields, and cross-crate resolution can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- Cross-crate fixtures are sensitive to crate names, exported macro contexts, and the order in which compiletest builds support crates.

## Test and Build Signals
- Compiletest directives present: `//@ aux-build:use_by_macro.rs`.
- Expected diagnostics include: `ERROR cannot find struct, variant or union type \`MyStruct\` in this scope`.
- Local metrics: `23` line(s), `1` function(s), `0` trait(s), `0` impl block(s), and `0` macro definition(s).
