# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/windows/import-name-type-unsupported-link-kind.rs

## Purpose
Validates `import_name_type` parsing and target restrictions for Windows raw-dylib import generation. This source is a Windows raw-dylib import attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(no_core, rustc_attrs, lang_items)], #![no_core], #![crate_type = "lib"]
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C, link(name = "foo", import_name_type = "decorated"), link(name = "bar", kind = "static", import_name_type = "decorated"), link(name = "bar", import_name_type = "decorated", kind = "raw-dylib")
- Declared Rust items include type can, type can.

## Control Flow
- Compiletest first applies directives such as add-minicore, compile-flags: --target i686-pc-windows-msvc, needs-llvm-components: x86, ignore-backends: gcc, expected diagnostic: ^ ERROR import name type can only be used with link kind `raw-dylib`, expected diagnostic: ^ ERROR import name type can only be used with link kind `raw-dylib`.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags --target i686-pc-windows-msvc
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
- Compiletest directives: compile-flags: --target i686-pc-windows-msvc, needs-llvm-components: x86, ignore-backends: gcc.
- Expected diagnostics include expected ^ ERROR import name type can only be used with link kind `raw-dylib`, expected ^ ERROR import name type can only be used with link kind `raw-dylib`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
