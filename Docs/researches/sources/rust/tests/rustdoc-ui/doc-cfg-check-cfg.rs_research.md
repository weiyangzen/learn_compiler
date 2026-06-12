# Research: sources/rust/tests/rustdoc-ui/doc-cfg-check-cfg.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI diagnostic behavior for doc cfg check cfg. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.

## Important APIs/Data Structures
- Declared Rust surface: function `foo`, function `bar`, module `module`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(cfg(foo))]`, `#[allow(unexpected_cfgs)]`, `#[doc(cfg(bar))]`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.

## Dependencies
- Compiletest directives: `//@ check-pass`, `//@ no-auto-check-cfg`, `//@ revisions: no_check cfg_empty cfg_foo`, `//@[cfg_empty] compile-flags: --check-cfg cfg()`, `//@[cfg_foo] compile-flags: --check-cfg cfg(foo)`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(cfg(foo))]`, `#[allow(unexpected_cfgs)]`, `#[doc(cfg(bar))]`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 25 lines, read directly from the listed source file.
- Visible harness directives include `//@ check-pass`, `//@ no-auto-check-cfg`, `//@ revisions: no_check cfg_empty cfg_foo`, `//@[cfg_empty] compile-flags: --check-cfg cfg()`, `//@[cfg_foo] compile-flags: --check-cfg cfg(foo)`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
