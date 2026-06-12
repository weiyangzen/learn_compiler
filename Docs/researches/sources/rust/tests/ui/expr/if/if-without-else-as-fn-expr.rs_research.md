# Research: sources/rust/tests/ui/expr/if/if-without-else-as-fn-expr.rs

## Purpose
This report covers only the listed source file. The file checks missing-else diagnostics when an if expression is used where a function must return usize.

## Important APIs/Data Structures
Key source-level items detected:
- `fn foo(bar: usize) -> usize {`
- `fn foo2(bar: usize) -> usize {`
- `fn foo3(bar: usize) -> usize {`
- `fn foo_let(bar: usize) -> usize {`
- `fn foo2_let(bar: usize) -> usize {`
- `fn foo3_let(bar: usize) -> usize {`
- `fn main() {`
Expected diagnostic markers include:
- `//~^^^ ERROR \`if\` may be missing an \`else\` clause`
- `//~^^^ ERROR \`if\` may be missing an \`else\` clause`
- `//~^^^ ERROR \`if\` may be missing an \`else\` clause`
- `//~^^^ ERROR \`if\` may be missing an \`else\` clause`
- `//~^^^ ERROR \`if\` may be missing an \`else\` clause`
- `//~^^^ ERROR \`if\` may be missing an \`else\` clause`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow is an `if`, `else if`, or `if let` chain whose branches force a specific type, reachability, or parser-recovery outcome.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (6 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=6, warnings=0, notes/help=0.
