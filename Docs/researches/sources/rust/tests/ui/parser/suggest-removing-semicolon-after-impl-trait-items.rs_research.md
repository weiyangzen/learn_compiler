# Research: sources/rust/tests/ui/parser/suggest-removing-semicolon-after-impl-trait-items.rs

## Purpose
This rustfix UI test verifies the parser's suggestion for an unnecessary semicolon after a trait method body. It keeps diagnostics helpful for `fn bar() {};` inside trait item lists.

## Important APIs/Data Structures
The file declares trait `Foo` containing `fn bar() {};`. The key syntactic structure is a provided trait method body followed by an extra semicolon that becomes a non-item.

## Control Flow
The parser accepts `fn bar() {}` as a trait item with a body, then sees the trailing `;` in the item list and emits `non-item in item list`. The test expects recovery and rustfix to remove the semicolon.

## Dependencies
The file has no external dependencies. It depends on trait item parsing and item-list recovery suggestions.

## Integration Points
`//@ run-rustfix` makes the file an integration point for machine-applicable semicolon removal. It also helps ensure trait and impl item-list diagnostics remain aligned.

## Risks
Parser changes may choose to silently accept the extra semicolon or emit a generic unexpected-token error, weakening the intended fix. Suggestion span drift can make rustfix remove too much or too little.

## Test/Build Signals
The expected signal is a `non-item in item list` error with a rustfix-applicable removal of the semicolon after `fn bar() {}`.
