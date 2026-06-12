# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/windows/dlltool-failed.rs

## Purpose
Exercises rustc error handling when Windows raw-dylib import-library generation invokes an invalid or failing dlltool path. This source is a Windows raw-dylib import attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Linkage/FFI attributes and extern surfaces: extern ABI C, link(name = "foo", kind = "raw-dylib"), link_name @1
- Declared Rust items include type lib, fn f, fn lib_main.

## Control Flow
- Compiletest first applies directives such as needs-dlltool, compile-flags: --crate-type lib --emit link, normalize-stderr: "[^ ']*/dlltool.exe" -> "$$DLLTOOL", normalize-stderr: "[^ ]*/foo.dll_imports.def" -> "$$DEF_FILE", normalize-stderr: "[^ ]*/foo.dll_imports.lib" -> "$$LIB_FILE", normalize-stderr: "-m [^ ]*" -> "$$TARGET_MACHINE", normalize-stderr: "-f [^ ]*" -> "$$ASM_FLAGS", expected diagnostic: ? ERROR dlltool could not create import library with.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags --crate-type lib --emit link
- needs-dlltool
- Target dependency on Windows import-library generation and raw-dylib support.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: needs-dlltool, compile-flags: --crate-type lib --emit link.
- Expected diagnostics include expected ? ERROR dlltool could not create import library with.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
