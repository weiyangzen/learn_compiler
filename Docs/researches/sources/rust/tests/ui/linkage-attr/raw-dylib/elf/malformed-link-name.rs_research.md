# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/elf/malformed-link-name.rs

## Purpose
Validates diagnostics for malformed ELF raw-dylib link names before rustc forwards them to the linker. This source is a ELF raw-dylib linkage attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(raw_dylib_elf)], #![allow(incomplete_features)]
- Linkage/FFI attributes and extern surfaces: extern ABI C, link(name = "libc.so.6", kind = "raw-dylib", modifiers = "+verbatim"), link_name exit@, link_name @GLIBC_2.2.5, link_name exit@@GLIBC_2.2.5
- Declared Rust items include fn exit_0, fn exit_1, fn exit_2, fn main.

## Control Flow
- Compiletest first applies directives such as only-elf, needs-dynamic-linking, check-fail.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- needs-dynamic-linking
- Target dependency on ELF dynamic linking and, for several tests, GNU x86_64 behavior.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: only-elf, needs-dynamic-linking.
- Expected diagnostics include expected ERROR link name must be well-formed if link kind is `raw-dylib`, expected ERROR link name must be well-formed if link kind is `raw-dylib`, expected ERROR link name must be well-formed if link kind is `raw-dylib`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
