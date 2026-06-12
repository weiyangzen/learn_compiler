# Research: sources/rust/tests/ui/expr/malformed_closure/ruby_style_closure_successful_parse.rs

## Purpose
This report covers only the listed source file. The file checks the case where ruby-style closure syntax parses but produces the wrong argument type.

## Important APIs/Data Structures
Key source-level items detected:
- `const x: usize =42;`
- `fn main() {`
Expected diagnostic markers include:
- `let p = Some(45).and_then({|x| //~ ERROR expected a \`FnOnce({integer})\` closure, found \`Option<usize>\``

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow is a closure-like expression in a call or binding; rustc must recover enough syntax to emit the expected targeted error.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Parser recovery can easily produce extra diagnostics, so the risk is both missing the intended error and emitting too many follow-on errors.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
