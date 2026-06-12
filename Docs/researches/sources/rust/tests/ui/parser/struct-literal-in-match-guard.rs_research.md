# Research: sources/rust/tests/ui/parser/struct-literal-in-match-guard.rs

## Purpose
This check-pass parser test documents that struct literals are allowed in `match` guards, unlike some other condition positions. It regresses behavior noted in rust-lang/rust pull request discussion around guard parsing.

## Important APIs/Data Structures
The file defines `struct Foo { x: isize }`, derives `PartialEq`, and defines `foo(f: Foo)` with a `match` containing guards. The guards use `f == Foo { x: 42 }` and `if let Foo { x: 0.. } = Foo { x: 42 }`.

## Control Flow
Inside `foo`, the match arms parse guard expressions after `if`. The parser must treat the guard context as allowing struct literals, including both equality expressions and `if let` guards with struct patterns.

## Dependencies
The test has no external dependencies. It relies on builtin derive support for `PartialEq` and parser context rules for match guards.

## Integration Points
The `//@ check-pass` directive confirms this is valid syntax. The file complements negative tests that reject struct literals in `if`, `while`, `for`, and `match` scrutinee contexts without parentheses.

## Risks
A broad restriction on struct literals in condition-like contexts could accidentally include match guards and reject this valid code. Conversely, relaxing invalid contexts should not rely on this file alone.

## Test/Build Signals
The expected signal is a successful check. Any parser error around `Foo { x: 42 }` in a guard means the match guard exception regressed.
