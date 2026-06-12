# Research: sources/rust/tests/ui/extern/extern-C-str-arg-ice-80125.rs

## Purpose
This report covers only the listed source file. The file regresses FFI-safety warnings for extern callbacks involving str and wrapper structs.

## Important APIs/Data Structures
Key source-level items detected:
- `type ExternCallback = extern "C" fn(*const u8, u32, str);`
- `pub struct Struct(ExternCallback);`
- `pub extern "C" fn register_something(bind: ExternCallback) -> Struct {`
- `fn main() {}`
Expected diagnostic markers include:
- `//~^ WARN \`extern\` fn uses type \`str\`, which is not FFI-safe`
- `//~^ WARN \`extern\` fn uses type \`str\`, which is not FFI-safe`
- `//~^^ WARN \`extern\` fn uses type \`Struct\`, which is not FFI-safe`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Compiletest mode: check-pass.
- Expected diagnostics are embedded with compiletest annotations (3 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ check-pass
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=3, notes/help=0.
