# Research: sources/rust/tests/ui/extern/extern-no-mangle.rs

## Purpose
This report covers only the listed source file. The file checks specialized unused-attribute warnings for no_mangle on foreign items.

## Important APIs/Data Structures
Key source-level items detected:
- `pub static FOO: u8;`
- `pub fn bar();`
- `fn no_new_warn() {`
- `fn main() {}`
Expected diagnostic markers include:
- `//~^ WARNING attribute cannot be used on`
- `//~| WARN previously accepted`
- `//~^ WARNING attribute cannot be used on`
- `//~| WARN previously accepted`
- `//~^ WARNING attribute cannot be used on`
- `//~| WARN previously accepted`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Compiletest mode: build-pass.
- Expected diagnostics are embedded with compiletest annotations (6 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- #![warn(unused_attributes)]
- //@ build-pass
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=9, notes/help=0.
