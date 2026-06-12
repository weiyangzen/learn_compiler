# Research: sources/rust/tests/ui/symbol-names/trait-objects.rs

## Purpose
This Rust UI fixture covers symbol naming, mangling, and demangling output. It is a UI compiletest test centered on `method`, `main`, `Bar`, `Foo`, `Baz` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `method`, `main`.
- Local types, traits, aliases, or unions: `Bar`, `Foo`, `Baz`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Bar for &dyn FnMut(&u8)`, `Foo for &(dyn FnMut(&u8) + for<'b> Send)`, `Baz for &(dyn for<'b> Send + FnMut(&u8))`.
- Attributes that shape the test surface: `rustc_dump_symbol_name`.
- The externally visible API is the generated symbol name stream, usually inspected through compile flags or comments that encode expected mangled/demangled forms.

## Control Flow
The file declares items that force monomorphization or symbol emission; compiletest/rustc then emits object, LLVM IR, or symbol-name output for comparison rather than relying on complex runtime flow.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: rustc_attrs; rustc symbol mangling, monomorphization, and codegen output.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `build-fail`, `revisions: v0`, `[v0]compile-flags: -C symbol-mangling-version=v0`, `[v0]normalize-stderr: "core\[.*?\]" -> "core[HASH]"`. Revision-specific expectations are used for `v0`. Rustc invocation integration is visible through `[v0]compile-flags: -C symbol-mangling-version=v0`. Codegen integration matters because symbol names are observed after lowering and monomorphization, not just during type checking.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; symbol output is sensitive to mangling-version defaults, codegen backend behavior, and monomorphization reachability.

## Test/Build Signals
Compiletest directives: `build-fail`, `revisions: v0`, `[v0]compile-flags: -C symbol-mangling-version=v0`, `[v0]normalize-stderr: "core\[.*?\]" -> "core[HASH]"`. Feature gates: `rustc_attrs`. Rustc/environment flags: `[v0]compile-flags: -C symbol-mangling-version=v0`. Build signal: symbol or codegen output is compared through the associated UI/codegen expectations.
