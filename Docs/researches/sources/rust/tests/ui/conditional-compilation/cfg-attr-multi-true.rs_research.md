# Research: sources/rust/tests/ui/conditional-compilation/cfg-attr-multi-true.rs

## Purpose
This Rust UI test covers conditional compilation parsing, validation, and name resolution. It is a diagnostic regression fixture centered on `new`, `main`, `MustUseDeprecated` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `new`, `main`.
- Local types, traits, aliases, or unions: `MustUseDeprecated`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `MustUseDeprecated`.
- Conditional-compilation expressions and attributes: `true, deprecated, must_use`.

## Control Flow
The compiler evaluates `cfg` and `cfg_attr` predicates before or during parsing/name resolution, so the interesting paths are item inclusion, attribute expansion, and validation of malformed predicates rather than ordinary runtime execution.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; rustc cfg/cfg_attr parser, evaluator, and name resolver.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `check-pass`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; cfg parser recovery and early attribute expansion are span-sensitive.

## Test/Build Signals
Compiletest directives: `check-pass`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
