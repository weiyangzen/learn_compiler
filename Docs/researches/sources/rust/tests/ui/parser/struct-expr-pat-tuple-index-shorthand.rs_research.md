# Research: sources/rust/tests/ui/parser/struct-expr-pat-tuple-index-shorthand.rs

## Purpose
This test ensures tuple field indices cannot be used as shorthand field names in struct patterns or struct expressions. It prevents numeric tuple indices from being treated like identifiers in braced tuple-struct syntax.

## Important APIs/Data Structures
The file defines tuple struct `Rgb(u8, u8, u8)` and a cfg-disabled function `scope` containing malformed `Rgb { 0, 1, 2 }` uses. The key data shape is a tuple struct accessed through braced syntax.

## Control Flow
Although `scope` is under `#[cfg(false)]`, its body still verifies syntax-level rejection in this UI context. The parser encounters numeric tokens where field identifiers are required and reports `expected identifier`.

## Dependencies
There are no external dependencies. The test depends on the parser's struct expression and pattern field parsers and their treatment of tuple index tokens.

## Integration Points
The diagnostic comments integrate with UI testing. The comments explicitly state the goal: this should remain a syntax error, not merely a later semantic rejection.

## Risks
If field shorthand parsing is generalized too far, numeric fields could be accidentally parsed as identifiers. Diagnostic recovery currently notes limited reporting for the first pattern case, so improvements may need expected-output updates.

## Test/Build Signals
The file is expected to fail with `expected identifier, found '0'` and, in expression context, additional errors for `1` and `2`. These diagnostics confirm tuple index shorthand remains invalid.
