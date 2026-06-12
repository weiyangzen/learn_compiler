# Research: sources/rust/tests/ui/linkage-attr/raw-dylib/windows/link-ordinal-too-many-arguments.rs

## Purpose
Validates `#[link_ordinal]` syntax, placement, range checks, and compatibility with Windows raw-dylib imports. This source is a Windows raw-dylib import attribute test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Linkage/FFI attributes and extern surfaces: extern ABI C, link(name = "foo")
- Declared Rust items include static mut, fn foo, fn main.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ ERROR malformed `link_ordinal` attribute input, expected diagnostic: | NOTE expected a single argument, expected diagnostic: | NOTE for more information, visit, expected diagnostic: ^ ERROR malformed `link_ordinal` attribute input, expected diagnostic: | NOTE expected a single argument, expected diagnostic: | NOTE for more information, visit.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Target dependency on Windows import-library generation and raw-dylib support.

## Integration Points
- Integrates with rustc native library metadata lowering, raw-dylib validation, import-library generation, and final linker invocation.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Platform availability is fragile: target filters, external tools such as dlltool, and linker support must match the compiletest directives.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ^ ERROR malformed `link_ordinal` attribute input, expected | NOTE expected a single argument, expected | NOTE for more information, visit, expected ^ ERROR malformed `link_ordinal` attribute input, expected | NOTE expected a single argument, expected | NOTE for more information, visit.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
