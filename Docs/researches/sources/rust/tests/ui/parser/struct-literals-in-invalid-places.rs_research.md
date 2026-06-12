# Research: sources/rust/tests/ui/parser/struct-literals-in-invalid-places.rs

## Purpose
This UI test exercises parser diagnostics for unparenthesized struct literals in syntactic positions where they are not allowed, such as `if`, `while`, `for`, and `match` conditions. It also covers enum variant comparisons and qualified paths in these contexts.

## Important APIs/Data Structures
The file defines `Foo`, method `Foo::hi`, enum `E` with struct variants, helper `one`, and trait `Trait`. The core data structures are struct and enum variant literals used in expression positions that require disambiguation.

## Control Flow
`main` contains a series of malformed control-flow constructs. The parser reaches each condition or scrutinee, sees a struct literal body, and emits `struct literals are not allowed here`, while later type checking can also emit iterator or type mismatch diagnostics. Nested closure and associated type path cases test recovery in more complex expressions.

## Dependencies
The test is self-contained and uses only standard language constructs. It depends on parser restrictions for expression grammar, enum/struct literal recognition, and later diagnostic layers for secondary errors.

## Integration Points
Inline UI annotations make this a broad integration point between parser disambiguation, diagnostic recovery, and type checking. It pairs naturally with the positive match-guard test to define where struct literals are allowed.

## Risks
Parser refactors around expression precedence or condition grammar can either accept invalid unparenthesized struct literals or produce less helpful generic errors. Changes to qualified path parsing may alter the extra experimental-feature diagnostic.

## Test/Build Signals
The expected build fails with multiple `struct literals are not allowed here` diagnostics plus selected secondary errors. A good run shows the parser parenthesizes or suggests around struct literals consistently without losing later checks.
