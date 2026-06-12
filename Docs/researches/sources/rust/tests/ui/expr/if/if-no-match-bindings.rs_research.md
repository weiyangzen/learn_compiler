# Research: sources/rust/tests/ui/expr/if/if-no-match-bindings.rs

## Purpose
This report covers only the listed source file. The file contrasts match default binding behavior with stricter bool requirements in if and while conditions.

## Important APIs/Data Structures
Key source-level items detected:
- `fn b_ref<'a>() -> &'a bool { &true }`
- `fn b_mut_ref<'a>() -> &'a mut bool { &mut true }`
- `fn main() {`
Expected diagnostic markers include:
- `//~^ ERROR: cannot return reference to temporary`
- `if b_ref() {} //~ ERROR mismatched types [E0308]`
- `if b_mut_ref() {} //~ ERROR mismatched types [E0308]`
- `if &true {} //~ ERROR mismatched types [E0308]`
- `if &mut true {} //~ ERROR mismatched types [E0308]`
- `while b_ref() {} //~ ERROR mismatched types [E0308]`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow is an `if`, `else if`, or `if let` chain whose branches force a specific type, reachability, or parser-recovery outcome.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (9 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=9, warnings=0, notes/help=0.
