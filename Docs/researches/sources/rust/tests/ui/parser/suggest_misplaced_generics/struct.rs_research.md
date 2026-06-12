# Research: sources/rust/tests/ui/parser/suggest_misplaced_generics/struct.rs

## Purpose
This rustfix UI test verifies misplaced generic suggestions for struct items. It covers issue 103366 for `struct<T> Foo`.

## Important APIs/Data Structures
The file contains invalid `struct<T> Foo { x: T }`. The key structure is a named-field struct where the generic type parameter appears before the struct name.

## Control Flow
The parser reads `struct`, expects an identifier, and encounters `<`. It emits the expected parser error and suggests moving `<T>` after `Foo`.

## Dependencies
The file is self-contained. It depends on struct item parsing and generic-list recovery.

## Integration Points
`//@ run-rustfix` checks that the suggestion can be applied. The help annotation fixes the diagnostic contract for struct names.

## Risks
The parser must preserve both the generic list and struct body while recovering. Incorrect spans could produce `struct Foo { x: T }<T>` or another invalid rewrite.

## Test/Build Signals
The expected signal is `expected identifier, found '<'` plus help to place the generic parameter name after the struct name.
