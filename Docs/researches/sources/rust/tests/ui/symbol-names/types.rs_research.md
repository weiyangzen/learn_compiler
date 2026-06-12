# Research: sources/rust/tests/ui/symbol-names/types.rs

## Purpose
This Rust UI fixture covers symbol naming, mangling, and demangling output. It is a UI compiletest test centered on `b`, `main`, `Type` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `b`, `main`.
- Local types, traits, aliases, or unions: `Type`.
- Constants and statics: `ZERO`.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Type<bool>`, `Type<char>`, `Type<i8>`, `Type<i16>`, `Type<i32>`, `Type<i64>`, `Type<u8>`, `Type<u16>`, `Type<u32>`, `Type<u64>`, plus 16 more.
- Attributes that shape the test surface: `rustc_dump_symbol_name`.
- The externally visible API is the generated symbol name stream, usually inspected through compile flags or comments that encode expected mangled/demangled forms.

## Control Flow
The file declares items that force monomorphization or symbol emission; compiletest/rustc then emits object, LLVM IR, or symbol-name output for comparison rather than relying on complex runtime flow.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: never_type, rustc_attrs, f128, f16; rustc symbol mangling, monomorphization, and codegen output.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `build-fail`, `revisions: legacy verbose-legacy v0`, `compile-flags: --crate-name=a -Z unstable-options`, `[legacy] compile-flags: -Csymbol-mangling-version=legacy`, `[verbose-legacy] compile-flags: -Csymbol-mangling-version=legacy -Zverbose-internals`, `[v0] compile-flags: -Csymbol-mangling-version=v0`, `normalize-stderr: "h[[:xdigit:]]{16}" -> "h[HASH]"`, `[v0] normalize-stderr: "\[[[:xdigit:]]{16}\]" -> "[HASH]"`. Revision-specific expectations are used for `legacy`, `verbose-legacy`, `v0`. Rustc invocation integration is visible through `compile-flags: --crate-name=a -Z unstable-options`, `[legacy] compile-flags: -Csymbol-mangling-version=legacy`, `[verbose-legacy] compile-flags: -Csymbol-mangling-version=legacy -Zverbose-internals`, `[v0] compile-flags: -Csymbol-mangling-version=v0`. Codegen integration matters because symbol names are observed after lowering and monomorphization, not just during type checking.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; symbol output is sensitive to mangling-version defaults, codegen backend behavior, and monomorphization reachability.

## Test/Build Signals
Compiletest directives: `build-fail`, `revisions: legacy verbose-legacy v0`, `compile-flags: --crate-name=a -Z unstable-options`, `[legacy] compile-flags: -Csymbol-mangling-version=legacy`, `[verbose-legacy] compile-flags: -Csymbol-mangling-version=legacy -Zverbose-internals`, `[v0] compile-flags: -Csymbol-mangling-version=v0`, `normalize-stderr: "h[[:xdigit:]]{16}" -> "h[HASH]"`, `[v0] normalize-stderr: "\[[[:xdigit:]]{16}\]" -> "[HASH]"`. Feature gates: `never_type`, `rustc_attrs`, `f128`, `f16`. Rustc/environment flags: `compile-flags: --crate-name=a -Z unstable-options`, `[legacy] compile-flags: -Csymbol-mangling-version=legacy`, `[verbose-legacy] compile-flags: -Csymbol-mangling-version=legacy -Zverbose-internals`, `[v0] compile-flags: -Csymbol-mangling-version=v0`. Build signal: symbol or codegen output is compared through the associated UI/codegen expectations.
