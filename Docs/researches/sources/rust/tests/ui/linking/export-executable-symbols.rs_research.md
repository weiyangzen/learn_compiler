# Research: sources/rust/tests/ui/linking/export-executable-symbols.rs

## Purpose
Verifies exported symbol behavior, including `#[no_mangle]`, executable export settings, stripping, and unusual export names. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(rustc_private)]
- Linkage/FFI attributes and extern surfaces: extern ABI system, extern ABI system, link(name = "kernel32", kind = "raw-dylib")
- Declared Rust items include type PCSTR, type HMODULE, type FARPROC, const u8, fn hack, fn main, fn GetModuleHandleA, fn GetProcAddress.
- Export control is exercised through `#[no_mangle]` or no-mangle related compile flags.

## Control Flow
- Compiletest first applies directives such as run-pass, compile-flags: -Ctarget-feature=-crt-static -Zexport-executable-symbols, ignore-wasm, ignore-cross-compile, edition: 2024.
- At least one revision is expected to build and run successfully, making link/load behavior observable beyond type checking.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- extern crate libc
- compile-flags -Ctarget-feature=-crt-static -Zexport-executable-symbols
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.
- Uses standard library APIs or marker/types visible in the source.
- Uses core library APIs in the test surface.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: run-pass, compile-flags: -Ctarget-feature=-crt-static -Zexport-executable-symbols, ignore-wasm, ignore-cross-compile.
- Passing signal is successful compiletest execution under the selected mode and target filters.
