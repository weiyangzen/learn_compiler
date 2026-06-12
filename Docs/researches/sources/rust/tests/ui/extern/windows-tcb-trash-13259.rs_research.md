# Research: sources/rust/tests/ui/extern/windows-tcb-trash-13259.rs

## Purpose
This UI test targets external linkage, ABI syntax, or FFI boundary behavior in `windows-tcb-trash-13259`, keeping coverage on compiler handling of external symbols, foreign items, or ABI-sensitive constructs.

## Important APIs and Data Structures
functions: FormatMessageW, test, main; types: LPVOID, DWORD, LPWSTR; attributes: cfg(windows), cfg(not(windows))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them

## Dependencies
core/no_core surface; foreign ABI blocks system

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/extern/windows-tcb-trash-13259.rs`

## Risks
target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ run-pass
