# Research: sources/rust/tests/ui/sanitizer/auxiliary/asan_odr_win-2.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `asan-odr-win-2`. In compiletest terms, it is an auxiliary crate or helper for sibling UI tests.

## Important APIs/Data Structures
- fn `exposed_func`
- Attributes present: `#![crate_name = "othercrate"]`, `#![crate_type = "rlib"]`.

## Control Flow
- The test emits text through standard I/O macros or `Write`, making output ordering and pipe behavior relevant.

## Dependencies
- Notable library paths referenced: `std::panic`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z sanitizer=address`.
- As an auxiliary source, its public symbols/macros/attributes are intended to be consumed by sibling tests rather than validated alone.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `no-prefer-dynamic`, `compile-flags: -Z sanitizer=address`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![crate_name = "othercrate"]`, `#![crate_type = "rlib"]`.
- Source size: 11 line(s), 255 byte(s), from the listed file only.
