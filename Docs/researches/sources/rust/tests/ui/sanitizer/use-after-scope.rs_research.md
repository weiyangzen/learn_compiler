# Research: sources/rust/tests/ui/sanitizer/use-after-scope.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `use-after-scope`. In compiletest terms, it is expected to fail at runtime.

## Important APIs/Data Structures
- static `mut`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Notable library paths referenced: `std::ptr`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Zsanitizer=address -C unsafe-allow-abi-mismatch=sanitizer`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Stack-depth and overflow behavior depends on target stack probing, sanitizer/runtime options, and optimization level.
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-address`, `ignore-cross-compile`, `compile-flags: -Zsanitizer=address -C unsafe-allow-abi-mismatch=sanitizer`, `run-fail-or-crash`, `error-pattern: ERROR: AddressSanitizer: stack-use-after-scope`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 0.
- Source size: 20 line(s), 472 byte(s), from the listed file only.
