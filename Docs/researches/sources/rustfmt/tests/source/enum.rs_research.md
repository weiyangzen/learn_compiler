# Research: sources/rustfmt/tests/source/enum.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-wrap_comments: true`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `nested_enum_test`; structs: `EmptyWithComment`; enums: `Test`, `Foo`, `EmptyWithComment`, `Bar`, `LongVariants`, `StructLikeVariants`, `X`, `EnumWithAttributes`, and 19 more; attributes: `atrr`, `someAttr(test)`, `Attr50`, `rustfmt::skip`, `another_attr`, `attr2`, and 11 more.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, comment and doc-comment rewriting, unresolved crate paths used as syntax fixtures. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, documentation comments, closures, method chains, where clauses, attributes.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-wrap_comments: true`
