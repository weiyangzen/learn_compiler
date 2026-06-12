# Research: sources/rust/tests/ui/sanitizer/dataflow.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `dataflow`. Source comments summarize the scenario as: Verifies that labels are propagated through loads and stores.. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- type `dfsan_label`
- fn `propagate2`
- fn `propagate`
- fn `main`
- Attributes present: `#![allow(non_camel_case_types)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Imports: `std::mem::size_of`, `std::os::raw::{c_int, c_long, c_void}`.
- Notable library paths referenced: `std::mem`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Zsanitizer=dataflow -Zsanitizer-dataflow-abilist={{src-base}}/sanitizer/dataflow-abilist.txt -C unsafe-allow-abi-mismatch=sanitizer`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-dataflow`, `run-pass`, `compile-flags: -Zsanitizer=dataflow -Zsanitizer-dataflow-abilist={{src-base}}/sanitizer/dataflow-abilist.txt -C unsafe-allow-abi-mismatch=sanitizer`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![allow(non_camel_case_types)]`.
- Source size: 61 line(s), 2054 byte(s), from the listed file only.
