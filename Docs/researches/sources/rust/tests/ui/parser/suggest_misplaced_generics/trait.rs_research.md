# Research: sources/rust/tests/ui/parser/suggest_misplaced_generics/trait.rs

## Purpose
This rustfix UI test verifies misplaced generic suggestions for trait declarations. It covers issue 103366 for `trait<T> Foo`.

## Important APIs/Data Structures
The file contains invalid `trait<T> Foo { }`. The key construct is a trait item with a generic parameter list before the trait identifier.

## Control Flow
The parser reads `trait`, expects the trait name, and sees `<`. It reports `expected identifier, found '<'`, then recovers enough to associate `Foo` as the name and suggest moving `<T>` after it.

## Dependencies
There are no external dependencies. The test depends on trait item parsing and misplaced-generic diagnostics.

## Integration Points
`//@ run-rustfix` validates the emitted help as a fix. The annotation is on the trait body line, so span stability across multiline formatting matters.

## Risks
Trait parser recovery must distinguish misplaced generics from malformed trait names or bounds. Suggestion code must keep the trait body intact.

## Test/Build Signals
The expected result is a parser error at `<` with help to place the generic parameter name after the trait name. Rustfix should produce `trait Foo<T> {}`.
