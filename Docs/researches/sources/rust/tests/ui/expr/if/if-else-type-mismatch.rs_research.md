# Research: sources/rust/tests/ui/expr/if/if-else-type-mismatch.rs

## Purpose
This report covers only the listed source file. The file exercises multiple incompatible branch combinations, including semicolon-induced unit results.

## Important APIs/Data Structures
Key source-level items detected:
- `fn main() {`
Expected diagnostic markers include:
- `//~^^ ERROR \`if\` and \`else\` have incompatible types`
- `//~^ ERROR \`if\` and \`else\` have incompatible types`
- `//~^^ ERROR \`if\` and \`else\` have incompatible types`
- `//~^^ ERROR \`if\` and \`else\` have incompatible types`
- `//~^^ ERROR \`if\` and \`else\` have incompatible types`
- `//~^^ ERROR \`if\` and \`else\` have incompatible types`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow is an `if`, `else if`, or `if let` chain whose branches force a specific type, reachability, or parser-recovery outcome.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (8 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=8, warnings=0, notes/help=0.
