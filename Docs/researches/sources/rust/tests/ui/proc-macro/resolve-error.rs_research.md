# Research: sources/rust/tests/ui/proc-macro/resolve-error.rs
## Purpose
This file is a proc-macro UI regression test for `resolve error`. It exercises procedural macro token handling. The leading source comment notes: `Interpreted as an unstable custom attribute`.

## Important APIs/Data Structures
- declares `FooWithLongNam`
- declares `attr_proc_mac`
- declares `Foo`
- declares `Bar`
- declares `Asdf`
- declares `A`
- declares `B`
- declares `C`
- declares `main`

## Control Flow
- The file drives behavior through main function, closures, macro expansion.
- Primary callable bodies include: `main`.

## Dependencies
- imports `extern crate derive_foo;`
- imports `extern crate derive_clona;`
- imports `extern crate test_macros;`
- imports `use test_macros::empty as bang_proc_macro;`
- imports `use test_macros::empty_attr as attr_proc_macro;`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Participates in the proc-macro host/client boundary via `proc_macro` token streams and macro attributes.

## Risks
- Token spacing, span hygiene, raw identifiers, and diagnostic locations can regress without changing normal Rust semantics.

## Test/Build Signals
- Directive signal: `//@ proc-macro: derive-foo.rs`
- Directive signal: `//@ proc-macro: derive-clona.rs`
- Directive signal: `//@ proc-macro: test-macros.rs`
- Inline diagnostic expectation: `//~^ ERROR cannot find`
- Inline diagnostic expectation: `//~| ERROR cannot find`
- Inline diagnostic expectation: `#[attr_proc_macra] //~ ERROR cannot find attribute `attr_proc_macra` in this scope`
- Inline diagnostic expectation: `#[FooWithLongNan] //~ ERROR cannot find attribute `FooWithLongNan` in this scope`
- Source size: 62 lines; non-comment Rust tokens are present in this listed file only.
