# Research: sources/rust/tests/ui/parser/suggest_misplaced_generics/type.rs

## Purpose
This rustfix UI test verifies misplaced generic suggestions for type aliases. It covers issue 103366 for `type<T> Foo = T`.

## Important APIs/Data Structures
The file contains invalid `type<T> Foo = T;`. The key construct is a type alias whose generic parameter list appears before the alias name.

## Control Flow
The parser reads `type`, expects an identifier, and encounters `<`. It reports the parser error, recognizes the misplaced generic list, and suggests placing it after `Foo`.

## Dependencies
The file is self-contained. It depends on type alias item parsing and generic parameter recovery.

## Integration Points
`//@ run-rustfix` ensures the suggestion is machine-applicable. This file completes the misplaced-generics matrix for item kinds alongside enum, fn, struct, and trait cases.

## Risks
Type alias syntax includes `=` after the name, so a bad suggestion span could reorder tokens around the alias target. Recovery should preserve `= T;` exactly.

## Test/Build Signals
The expected signal is `expected identifier, found '<'` and help to place the generic parameter name after the type name. Rustfix should produce `type Foo<T> = T;`.
