# Research: sources/rust/tests/ui/sanitizer/hwaddress.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `hwaddress`. Source comments summarize the scenario as: Avoid optimizing everything out.. In compiletest terms, it is expected to fail at runtime.

## Important APIs/Data Structures
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::hint::black_box`.
- Notable library paths referenced: `std::process`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z sanitizer=hwaddress -O -g -C unsafe-allow-abi-mismatch=sanitizer`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-hwaddress`, `compile-flags: -Z sanitizer=hwaddress -O -g -C unsafe-allow-abi-mismatch=sanitizer`, `run-fail`, `error-pattern: HWAddressSanitizer: tag-mismatch`.
- Inline diagnostic expectation markers: 0.
- Source size: 17 line(s), 437 byte(s), from the listed file only.
