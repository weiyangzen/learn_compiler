# Research: sources/rust/tests/ui/extern/issue-112363-extern-item-where-clauses-debug-ice.rs

## Purpose
This report covers only the listed source file. The file regresses extern item parsing with type aliases, where clauses, missing generics, and extern_types gating.

## Important APIs/Data Structures
Key source-level items detected:
- `type Item = [T] where [T]: Sized;`
- `fn main() {}`
Expected diagnostic markers include:
- `//~^ ERROR incorrect \`type\` inside \`extern\` block`
- `//~| ERROR \`type\`s inside \`extern\` blocks cannot have \`where\` clauses`
- `//~| ERROR cannot find type \`T\` in this scope`
- `//~| ERROR cannot find type \`T\` in this scope`
- `//~| ERROR extern types are experimental`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (5 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.
- Extern opaque types interact with unstable feature gates, layout rules, pointer metadata, and auto-trait assumptions.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=5, warnings=0, notes/help=0.
