# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/windows/multiple-declarations.rs

## Purpose
Checks how repeated raw-dylib foreign declarations for the same Windows DLL and symbols are handled. This source is a Windows raw-dylib import attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(clashing_extern_declarations)]
- Lint knobs referenced: lint clashing_extern_declarations
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI stdcall, link(name = "foo", kind = "raw-dylib"), link(name = "foo", kind = "raw-dylib")
- Declared Rust items include type lib, fn f, fn lib_main, fn f.

## Control Flow
- Compiletest first applies directives such as only-x86, only-windows, compile-flags: --crate-type lib --emit link, expected diagnostic: ^ ERROR multiple declarations of external function `f` from library `foo.dll` have different calling conve....
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags --crate-type lib --emit link
- Target dependency on Windows import-library generation and raw-dylib support.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: only-x86, only-windows, compile-flags: --crate-type lib --emit link.
- Expected diagnostics include expected ^ ERROR multiple declarations of external function `f` from library `foo.dll` have different calling conventions.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
