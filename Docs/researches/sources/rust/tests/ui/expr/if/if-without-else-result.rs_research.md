# Research: sources/rust/tests/ui/expr/if/if-without-else-result.rs

## Purpose
This report covers only the listed source file. The file checks E0317 when an if without else is assigned to a non-unit variable.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {`
Expected diagnostic markers include:
- `//@ dont-require-annotations: NOTE`
- `//~^ ERROR \`if\` may be missing an \`else\` clause [E0317]`
- `//~| NOTE expected \`bool\`, found \`()\``

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow is an `if`, `else if`, or `if let` chain whose branches force a specific type, reachability, or parser-recovery outcome.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (3 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ dont-require-annotations: NOTE
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=2.
