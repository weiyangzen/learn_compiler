# Research: sources/rust/tests/ui/parser/suggest_misplaced_generics/enum.rs

## Purpose
This rustfix UI test verifies the suggestion for generic parameters placed before an enum name. It covers issue 103366 for enum item syntax.

## Important APIs/Data Structures
The file contains invalid `enum<T> Foo { Variant(T) }`. The important structure is an enum item whose generic parameter list appears between the keyword and identifier instead of after the identifier.

## Control Flow
The parser reads `enum`, expects an identifier, and finds `<`. It reports `expected identifier, found '<'` and suggests moving the generic parameter name after `Foo`.

## Dependencies
The test is self-contained. It depends on item parsing for enums and misplaced-generic diagnostic generation.

## Integration Points
`//@ run-rustfix` connects the suggestion to automatic rewriting. The inline `HELP` annotation checks the user-facing guidance.

## Risks
Changes in enum item parsing could recover without preserving enough span information to move `<T>`. Rustfix must produce `enum Foo<T> { ... }` without disturbing the variant body.

## Test/Build Signals
The expected signal is a parser error at `<` plus help text saying to place the generic parameter name after the enum name.
