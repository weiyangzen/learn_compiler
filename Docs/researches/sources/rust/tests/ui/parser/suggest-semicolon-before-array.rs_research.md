# Research: sources/rust/tests/ui/parser/suggest-semicolon-before-array.rs

## Purpose
This rustfix UI test verifies the parser suggests a semicolon when a statement-like call is followed by an array expression in a function body. It targets the common `foo() [1, 3]` line-break ambiguity.

## Important APIs/Data Structures
The file defines `foo`, `bar -> [u8; 2]`, and `main`. The key body in `bar` is `foo()` followed by `[1, 3]` on the next line without a semicolon after the call.

## Control Flow
While parsing `bar`, the compiler treats `foo()` as an expression and then encounters `[` where the expression should have ended. It reports `expected ';', found '['` and rustfix should insert the missing semicolon before the array literal.

## Dependencies
The file has no external dependencies. It depends on statement parsing, expression continuation rules, and rustfix suggestion spans.

## Integration Points
The `//@ run-rustfix` directive ensures the diagnostic can be automatically applied. This file integrates parser recovery with function return type checking because the array expression should become the function's tail expression after the fix.

## Risks
Parser changes that treat `foo()[...]` indexing too eagerly across newlines could produce a different diagnostic. Suggestion spans must preserve the array literal as the return expression.

## Test/Build Signals
The expected build fails before rustfix with `expected ';', found '['`; after rustfix, the body should become a valid call statement followed by an array return expression.
