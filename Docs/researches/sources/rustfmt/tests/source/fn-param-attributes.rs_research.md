# Research: sources/rustfmt/tests/source/fn-param-attributes.rs

## Purpose

This rustfmt fixture covers function signature and body layout across comments, documentation comments, closures, method chains, attributes, cfg gates.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `foo`, `foo_b`, `add`, `main`, `bar`, `abc`, `really_really_really_loooooooooooooooooooong`; structs: `NamedSelfRefStruct`, `MutStruct`; attributes: `cfg(something)`, `cfg(foo)`, `allow(C)`, `cfg_attr(something, cfg(nothing))`, `test`, `must_use`, and 3 more.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture.

## Dependencies

The fixture depends on conditional compilation attributes, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, documentation comments, closures, method chains, attributes, cfg gates.

## Risks

Key risks are dropping, moving, or over-wrapping comments; changing cfg-gated item association.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure.
