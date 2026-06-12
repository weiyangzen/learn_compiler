# Research: sources/rust/tests/ui/extern/extern-main-fn.rs

## Purpose
This report covers only the listed source file. The file checks that an extern C main function has the wrong entry-point type.

## Important APIs/Data Structures
Key source-level items detected:
- `extern "C" fn main() {} //~ ERROR: \`main\` function has wrong type [E0580]`
Expected diagnostic markers include:
- `extern "C" fn main() {} //~ ERROR: \`main\` function has wrong type [E0580]`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (1 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=1, warnings=0, notes/help=0.
