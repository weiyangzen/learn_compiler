# Research: sources/rust/tests/ui/parser/suggest-assoc-const.rs

## Purpose
This rustfix UI test verifies that using `let` inside a trait item list produces a helpful suggestion toward an associated constant. It targets issue 101797.

## Important APIs/Data Structures
The file declares trait `Trait` with invalid item `let _X: i32;`. There are no runtime data structures; the key item-list syntax is a trait body containing a non-item keyword.

## Control Flow
The parser enters the trait item list and encounters `let` where an associated item is expected. It emits `non-item in item list` and should attach a machine-applicable fix suitable for rustfix.

## Dependencies
The test is self-contained. It depends on trait item parsing and diagnostics that map invalid `let` declarations to associated const syntax.

## Integration Points
`//@ run-rustfix` connects this file to rustfix verification. It also integrates parser errors with suggestion generation for associated items.

## Risks
Changing trait item recovery may degrade the suggestion or classify the error differently. If rustfix applicability changes, the test output may fail even if the parser still rejects `let`.

## Test/Build Signals
The expected signal is a compile failure with `non-item in item list` and a rustfix-capable suggestion. The file should not pass without transforming `let _X: i32;` into an associated constant form.
