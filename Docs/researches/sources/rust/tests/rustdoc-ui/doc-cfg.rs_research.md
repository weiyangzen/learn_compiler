# Research: sources/rust/tests/rustdoc-ui/doc-cfg.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI diagnostic behavior for doc cfg. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.

## Important APIs/Data Structures
- Declared Rust surface: function `foo`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(cfg(), cfg(foo, bar))]`, `#[doc(cfg())]`, `#[doc(cfg(foo, bar))]`, `#[doc(auto_cfg(hide(foo::bar)))]`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.
- This file intentionally exercises an error path, so successful testing means the expected diagnostic is emitted rather than ordinary documentation succeeding.

## Dependencies
- Compiletest directives: `//~^ ERROR`, `//~| ERROR`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(cfg(), cfg(foo, bar))]`, `#[doc(cfg())]`, `#[doc(cfg(foo, bar))]`, `#[doc(auto_cfg(hide(foo::bar)))]`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.
- The intended failure mode must stay precise; broad diagnostic changes may require expectation updates outside this source file.

## Test/Build Signals
- File size signal: 10 lines, read directly from the listed source file.
- Visible harness directives include `//~^ ERROR`, `//~| ERROR`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
