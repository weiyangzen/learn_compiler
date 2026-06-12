# Research: sources/rust/tests/ui/linking/no-gc-encapsulation-symbols.rs

## Purpose
Covers a focused rustc linking scenario through compiletest directives and small exported or referenced symbols. This source is a rustc linking behavior UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Linkage/FFI attributes and extern surfaces: extern ABI Rust, link_name __start_EXTERNFNS
- Declared Rust items include static SECTION_START, static EXTERN_FN_LOCAL, fn extern_fn, fn main.
- Retention behavior is exercised through `#[used]` on static data.

## Control Flow
- Compiletest first applies directives such as build-pass, only-x86_64-unknown-linux-gnu, ignore-backends: gcc.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc compiletest link orchestration and the platform linker selected by the directives.

## Integration Points
- Integrates with rustc session option parsing, crate-type selection, metadata propagation, symbol export collection, and platform linker command construction.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Native linker differences across GNU, MSVC, MinGW, Apple, or self-contained modes can create false failures if directives are too broad.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: build-pass, only-x86_64-unknown-linux-gnu, ignore-backends: gcc.
- Passing signal is successful compiletest execution under the selected mode and target filters.
