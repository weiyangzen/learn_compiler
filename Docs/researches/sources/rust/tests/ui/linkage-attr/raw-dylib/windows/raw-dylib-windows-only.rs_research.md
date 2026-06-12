# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/windows/raw-dylib-windows-only.rs

## Purpose
Ensures `kind = "raw-dylib"` is rejected or gated correctly on non-Windows targets. This source is a Windows raw-dylib import attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Linkage/FFI attributes and extern surfaces: extern ABI C, link(name = "foo", kind = "raw-dylib")
- Declared Rust items include type lib.

## Control Flow
- Compiletest first applies directives such as revisions: elf notelf, [elf] only-elf, [notelf] ignore-windows, [notelf] ignore-elf, compile-flags: --crate-type lib.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- compile-flags --crate-type lib
- Target dependency on Windows import-library generation and raw-dylib support.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: revisions: elf notelf, [elf] only-elf, [notelf] ignore-windows, [notelf] ignore-elf, compile-flags: --crate-type lib.
- Expected diagnostics include //[notelf]~^ ERROR: link kind `raw-dylib` is only supported on Windows targets, //[elf]~^^ ERROR: link kind `raw-dylib` is unstable on ELF platforms.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
