# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/elf/glibc-x86_64.rs

## Purpose
Verifies that ELF raw-dylib import metadata can reference a glibc shared object on x86_64 GNU targets and bind the declared C symbols. This source is a ELF raw-dylib linkage attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(incomplete_features)], #![feature(raw_dylib_elf)], #![no_std], #![no_main]
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, link(name = "c_nonshared", kind = "static")
- Declared Rust items include const c_char, const c_char, const c_char, const c_char, const c_char, fn callback, fn nftw_2_2_5, fn nftw_2_3_3, fn exit, fn __libc_start_main.
- Export control is exercised through `#[no_mangle]` or no-mangle related compile flags.

## Control Flow
- Compiletest first applies directives such as only-x86_64-unknown-linux-gnu, needs-dynamic-linking, run-pass, compile-flags: -Cpanic=abort, edition: 2024, ignore-backends: gcc.
- At least one revision is expected to build and run successfully, making link/load behavior observable beyond type checking.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- use core::ffi::{c_char, c_int}
- compile-flags -Cpanic=abort
- needs-dynamic-linking
- Target dependency on ELF dynamic linking and, for several tests, GNU x86_64 behavior.
- Uses core library APIs in the test surface.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: only-x86_64-unknown-linux-gnu, needs-dynamic-linking, run-pass, compile-flags: -Cpanic=abort, ignore-backends: gcc.
- Passing signal is successful compiletest execution under the selected mode and target filters.
