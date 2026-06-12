# Research: sources/rust/src/tools/rustfmt/tests/source/enum.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `enum Test`, `enum Foo`, `enum EmptyWithComment`, `enum enum`, `enum LongVariants`, `enum StructLikeVariants`, `enum X`, `enum EnumWithAttributes`, `enum SingleTuple`, `enum SingleStruct`, `enum GenericEnum`, `enum TestFormatFails`, `fn nested_enum_test`, `enum TestEnum`, `enum TestNestedFormatFail`, `struct EmptyWithComment`, plus 16 more. Rustfmt option markers: `wrap_comments: true`. Fixture metrics: 212 lines, 32 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
named functions include `nested_enum_test`; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
no explicit external dependency is present beyond Rust syntax and rustfmt fixture harness expectations.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `enum.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `wrap_comments: true`.
