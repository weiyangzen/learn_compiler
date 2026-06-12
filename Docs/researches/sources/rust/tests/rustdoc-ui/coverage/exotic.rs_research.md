# Research: sources/rust/tests/rustdoc-ui/coverage/exotic.rs

## Purpose
This Rust source is a rustdoc UI test for rustdoc UI documentation coverage behavior for exotic. It records command-line directives, doctest snippets, or diagnostics that the compiletest harness compares against expected rustdoc behavior.
Doc comments in the fixture include: the features only used in std also have entries in the table, so make sure those get pulled out; properly as well; woo, check it out, we can write our own primitive docs lol.

## Important APIs/Data Structures
- Declared Rust surface: module `prim_unit`, module `where_keyword`.
- Attributes that affect rustdoc/compiler behavior: `#[rustc_doc_primitive = "unit"]`, `#[doc(keyword="where")]`.

## Control Flow
- Compiletest invokes rustdoc according to the file directives and compares diagnostics, doctest behavior, or generated coverage output against checked expectations.

## Dependencies
- Compiletest directives: `//@ compile-flags:-Z unstable-options --show-coverage`, `//@ check-pass`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[rustc_doc_primitive = "unit"]`, `#[doc(keyword="where")]`.

## Integration Points
- Feeds the rustdoc UI compiletest suite; expected stderr/stdout files may live beside the source in the broader test tree, but this report is based only on the listed source.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 16 lines, read directly from the listed source file.
- Visible harness directives include `//@ compile-flags:-Z unstable-options --show-coverage`, `//@ check-pass`.
- A passing signal is compiletest accepting the rustdoc invocation and matching the expected diagnostics, coverage output, or doctest result encoded by directives/comments.
