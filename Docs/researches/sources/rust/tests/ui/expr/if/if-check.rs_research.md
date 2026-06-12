# Research: sources/rust/tests/ui/expr/if/if-check.rs

## Purpose
This report covers only the listed source file. The file runs the passing form of the same recursive evenness check and verifies the true branch completes.

## Important APIs/Data Structures
Key source-level items detected:
- `fn even(x: usize) -> bool {`
- `fn foo(x: usize) {`
- `pub fn main() { foo(2); }`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow is an `if`, `else if`, or `if let` chain whose branches force a specific type, reachability, or parser-recovery outcome. Runtime panic behavior is intentional and is checked by run-fail or thread-join assertions where applicable.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.

## Test/Build Signals
- //@ run-pass
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
