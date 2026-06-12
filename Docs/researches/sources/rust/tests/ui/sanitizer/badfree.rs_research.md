# Research: sources/rust/tests/ui/sanitizer/badfree.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `badfree`. In compiletest terms, it is expected to fail at runtime.

## Important APIs/Data Structures
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Imports: `std::ffi::c_void`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z sanitizer=address -O -C unsafe-allow-abi-mismatch=sanitizer`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-address`, `ignore-cross-compile`, `compile-flags: -Z sanitizer=address -O -C unsafe-allow-abi-mismatch=sanitizer`, `run-fail-or-crash`, `regex-error-pattern: AddressSanitizer: (SEGV|attempting free on address which was not malloc)`.
- Inline diagnostic expectation markers: 0.
- Source size: 20 line(s), 425 byte(s), from the listed file only.
