# Research: sources/rust/tests/ui/extern-flag/auxiliary/panic_handler.rs

## Purpose
This report covers only the listed source file. The file provides a no_std panic handler and eh_personality auxiliary crate for extern-flag dylib tests.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate unwind;`
- `pub fn begin_panic_handler(_info: &core::panic::PanicInfo<'_>) -> ! {`
- `extern "C" fn eh_personality(`

## Control Flow
The file is compiled as a library or auxiliary crate; downstream tests exercise the exported items. Compiletest supplies `--extern` options, then name resolution, prelude insertion, dependency privacy, or linking behavior determines the result.

## Dependencies
- crate attribute `#![no_std]`
- feature gate(s): lang_items, panic_unwind
- extern crate unwind
- core library paths via `core::`

## Integration Points
- The file integrates with the UI suite by being compiled directly and matching the resulting success or diagnostic output.

## Risks
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- #![feature(lang_items, panic_unwind)]
- #![no_std]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
