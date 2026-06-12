# Research: sources/rust/tests/ui/parser/suggest-semi-in-array.rs

## Purpose
This parser test checks diagnostics for an array expression missing a separator between elements or repeat syntax pieces. It ensures the parser reports the unexpected second literal clearly.

## Important APIs/Data Structures
The file contains `main` with `let v = [1 2];`. The relevant construct is an array literal where `1` is followed immediately by `2` without `,`, `;`, an operator, or another valid continuation.

## Control Flow
The parser enters the array expression, parses `1`, then encounters `2` while expecting a separator or terminator. It emits an error listing valid expected tokens.

## Dependencies
The test is self-contained. It depends on expression parsing for arrays and separator diagnostics.

## Integration Points
The inline `//~^ ERROR` annotation checks the exact parser expectation set. It complements tests that suggest inserting a semicolon before an array expression in statement context.

## Risks
Expression grammar changes can alter the expected-token list, which may require test updates. Recovery might also interpret `[1 2]` as a malformed repeat expression and change the diagnostic.

## Test/Build Signals
The expected result is a compile failure at `2` with `expected one of ',', '.', ';', '?', ']', or an operator`. No runtime behavior is involved.
