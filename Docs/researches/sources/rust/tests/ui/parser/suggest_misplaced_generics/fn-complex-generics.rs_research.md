# Research: sources/rust/tests/ui/parser/suggest_misplaced_generics/fn-complex-generics.rs

## Purpose
This rustfix UI test verifies suggestions for complex misplaced function generics. It ensures lifetimes, bounds, and associated type constraints can be moved after the function name.

## Important APIs/Data Structures
The file contains invalid `fn<'a, B: 'a + std::ops::Add<Output = u32>> f(_x: B) { }`. The important generic data includes lifetime `'a`, type parameter `B`, lifetime bound, trait bound, and associated type equality.

## Control Flow
The parser sees `fn` followed by `<` instead of an identifier, reports `expected identifier`, then recovers by identifying `f` as the function name and the preceding generic list as misplaced.

## Dependencies
Only standard path syntax `std::ops::Add` appears. The test depends on function item parsing, generic parameter parsing, and rustfix movement of a complex span.

## Integration Points
`//@ run-rustfix` requires the emitted suggestion to be machine-applicable. This file integrates parser recovery with generic-list preservation across nontrivial bounds.

## Risks
Suggestion code may mishandle nested `<Output = u32>` when locating the end of the misplaced generic list. A broken fix could drop bounds or produce invalid `fn f<'a, B: ...>`.

## Test/Build Signals
The expected signal is an error at the misplaced `<` and help to put the generic parameter name after the fn name. Rustfix should transform the declaration into conventional function generic syntax.
