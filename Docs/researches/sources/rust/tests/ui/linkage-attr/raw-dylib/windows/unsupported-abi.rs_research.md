# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/windows/unsupported-abi.rs

## Purpose
Confirms raw-dylib imports reject unsupported foreign ABIs rather than producing import-library metadata. This source is a Windows raw-dylib import attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![no_core], #![feature(no_core)]
- Linkage/FFI attributes and extern surfaces: extern ABI stdcall, link(name = "foo", kind = "raw-dylib"), link(kind = "raw-dylib")
- Declared Rust items include type lib, fn f, fn lib_main.

## Control Flow
- Compiletest first applies directives such as add-minicore, compile-flags: --target x86_64-pc-windows-msvc, compile-flags: --crate-type lib --emit link, needs-llvm-components: x86, ignore-backends: gcc, expected diagnostic: ^ WARN: unsupported_calling_conventions, expected diagnostic: | WARN: previously accepted, expected diagnostic: ^ ERROR ABI not supported by `#[link(kind = "raw-dylib")]` on this architecture.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- extern crate minicore
- compile-flags --target x86_64-pc-windows-msvc
- compile-flags --crate-type lib --emit link
- needs-llvm-components: x86
- Target dependency on Windows import-library generation and raw-dylib support.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: compile-flags: --target x86_64-pc-windows-msvc, compile-flags: --crate-type lib --emit link, needs-llvm-components: x86, ignore-backends: gcc.
- Expected diagnostics include expected ^ WARN: unsupported_calling_conventions, expected | WARN: previously accepted, expected ^ ERROR ABI not supported by `#[link(kind = "raw-dylib")]` on this architecture.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
