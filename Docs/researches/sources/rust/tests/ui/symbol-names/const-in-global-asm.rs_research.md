# Research: sources/rust/tests/ui/symbol-names/const-in-global-asm.rs

## Purpose
This Rust UI fixture covers symbol naming, mangling, and demangling output. It is a build-pass test centered on `foo`, `main` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `foo`, `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Attributes that shape the test surface: `rustc_dump_symbol_name`.
- The externally visible API is the generated symbol name stream, usually inspected through compile flags or comments that encode expected mangled/demangled forms.

## Control Flow
The file declares items that force monomorphization or symbol emission; compiletest/rustc then emits object, LLVM IR, or symbol-name output for comparison rather than relying on complex runtime flow.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; rustc symbol mangling, monomorphization, and codegen output.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `build-pass`, `compile-flags: -Clink-dead-code`, `needs-asm-support`. Rustc invocation integration is visible through `compile-flags: -Clink-dead-code`. Codegen integration matters because symbol names are observed after lowering and monomorphization, not just during type checking.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; symbol output is sensitive to mangling-version defaults, codegen backend behavior, and monomorphization reachability.

## Test/Build Signals
Compiletest directives: `build-pass`, `compile-flags: -Clink-dead-code`, `needs-asm-support`. Rustc/environment flags: `compile-flags: -Clink-dead-code`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
