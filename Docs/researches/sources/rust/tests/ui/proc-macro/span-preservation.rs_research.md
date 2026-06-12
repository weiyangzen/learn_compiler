# Research: sources/rust/tests/ui/proc-macro/span-preservation.rs
## Purpose
This file is a proc-macro UI regression test for `span preservation`. It records compiler behavior for this focused source fixture. The leading source comment notes: `For each of these, we should get the appropriate type mismatch error message,`.

## Important APIs/Data Structures
- declares `mismatch`
- declares `a`
- declares `b`
- declares `c`
- declares `Foo`
- declares `Bar`
- declares `bar`
- declares `baz`
- declares `rust_abi`
- declares `c_abi_escaped`
- declares `main`

## Control Flow
- The file drives behavior through main function, match expressions.
- Primary callable bodies include: `a`, `b`, `c`, `bar`, `baz`, `rust_abi`, `c_abi_escaped`, `main`.

## Dependencies
- imports `extern crate test_macros;`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- The primary risk is accidental drift in parser/type-checker/lint diagnostics not reflected in this focused fixture.

## Test/Build Signals
- Directive signal: `//@ proc-macro: test-macros.rs`
- Inline diagnostic expectation: `let x: usize = "hello"; //~ ERROR mismatched types`
- Inline diagnostic expectation: `Some(x) => { return x }, //~ ERROR mismatched types`
- Inline diagnostic expectation: `let x = Foo { a: 10isize }; //~ ERROR mismatched types`
- Inline diagnostic expectation: `let y = Foo { a: 10, b: 10isize }; //~ ERROR has no field named `b``
- Inline diagnostic expectation: `0 //~ ERROR mismatched types`
- Source size: 57 lines; non-comment Rust tokens are present in this listed file only.
