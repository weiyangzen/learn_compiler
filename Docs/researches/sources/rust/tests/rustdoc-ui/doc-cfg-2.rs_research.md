# Research: sources/rust/tests/rustdoc-ui/doc-cfg-2.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI diagnostic behavior for doc cfg 2. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.

## Important APIs/Data Structures
- Declared Rust surface: function `foo`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(cfg(foo), cfg(bar))]`, `#[doc(auto_cfg(42))]`, `#[doc(auto_cfg(hide(true)))]`, `#[doc(auto_cfg(hide(42)))]`, `#[doc(auto_cfg(hide("a")))]`, `#[doc(auto_cfg = 42)]`, `#[doc(auto_cfg = "a")]`, `#[doc(auto_cfg(hide(windows)))]`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.

## Dependencies
- Compiletest directives: `//~^ WARN unexpected `cfg` condition name: `foo``, `//~| WARN unexpected `cfg` condition name: `bar``, `//~^ WARN unexpected `cfg` condition name: `feature``.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(cfg(foo), cfg(bar))]`, `#[doc(auto_cfg(42))]`, `#[doc(auto_cfg(hide(true)))]`, `#[doc(auto_cfg(hide(42)))]`, `#[doc(auto_cfg(hide("a")))]`, `#[doc(auto_cfg = 42)]`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 19 lines, read directly from the listed source file.
- Visible harness directives include `//~^ WARN unexpected `cfg` condition name: `foo``, `//~| WARN unexpected `cfg` condition name: `bar``, `//~^ WARN unexpected `cfg` condition name: `feature``.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
