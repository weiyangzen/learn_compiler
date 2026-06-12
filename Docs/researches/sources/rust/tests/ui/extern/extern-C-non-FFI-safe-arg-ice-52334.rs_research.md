# Research: sources/rust/tests/ui/extern/extern-C-non-FFI-safe-arg-ice-52334.rs

## Purpose
This report covers only the listed source file. The file regresses casting extern functions involving non-FFI-safe CStr argument types without ICE.

## Important APIs/Data Structures
Key source-level items detected:
- `type Foo = extern "C" fn(::std::ffi::CStr);`
- `fn meh(blah: Foo);`
- `fn main() {`
Expected diagnostic markers include:
- `//~^ WARN \`extern\` fn uses type`
- `//~^ WARN \`extern\` block uses type`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- standard library paths via `std::`

## Integration Points
- Compiletest mode: check-pass.
- Expected diagnostics are embedded with compiletest annotations (2 diagnostic marker lines detected).
- stderr normalization is part of the contract, so output wording is intentionally filtered for target-dependent text.

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ check-pass
- //@ normalize-stderr: "\[i8\]" -> "[i8 or u8 (arch dependant)]"
- //@ normalize-stderr: "\[u8\]" -> "[i8 or u8 (arch dependant)]"
- #![allow(function_casts_as_integer)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=2, notes/help=0.
