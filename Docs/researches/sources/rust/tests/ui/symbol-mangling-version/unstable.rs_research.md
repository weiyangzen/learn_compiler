# Research: sources/rust/tests/ui/symbol-mangling-version/unstable.rs

## Purpose
This Rust UI fixture covers symbol mangling version flag validation. It is a UI compiletest test centered on `main` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- The externally visible API is the generated symbol name stream, usually inspected through compile flags or comments that encode expected mangled/demangled forms.

## Control Flow
Rustc option parsing and code generation select a mangling scheme before item lowering; the fixture verifies accepted, rejected, stable, or unstable mangling-version behavior.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; rustc symbol mangling, monomorphization, and codegen output.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `revisions: legacy legacy-ok hashed hashed-ok`, `[legacy] compile-flags: -Csymbol-mangling-version=legacy`, `[legacy-ok] check-pass`, `[legacy-ok] compile-flags: -Zunstable-options -Csymbol-mangling-version=legacy`, `[hashed] compile-flags: -Csymbol-mangling-version=hashed`, `[hashed-ok] check-pass`, `[hashed-ok] compile-flags: -Zunstable-options -Csymbol-mangling-version=hashed`. Revision-specific expectations are used for `legacy`, `legacy-ok`, `hashed`, `hashed-ok`. Rustc invocation integration is visible through `[legacy] compile-flags: -Csymbol-mangling-version=legacy`, `[legacy-ok] compile-flags: -Zunstable-options -Csymbol-mangling-version=legacy`, `[hashed] compile-flags: -Csymbol-mangling-version=hashed`, `[hashed-ok] compile-flags: -Zunstable-options -Csymbol-mangling-version=hashed`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; symbol output is sensitive to mangling-version defaults, codegen backend behavior, and monomorphization reachability.

## Test/Build Signals
Compiletest directives: `revisions: legacy legacy-ok hashed hashed-ok`, `[legacy] compile-flags: -Csymbol-mangling-version=legacy`, `[legacy-ok] check-pass`, `[legacy-ok] compile-flags: -Zunstable-options -Csymbol-mangling-version=legacy`, `[hashed] compile-flags: -Csymbol-mangling-version=hashed`, `[hashed-ok] check-pass`, `[hashed-ok] compile-flags: -Zunstable-options -Csymbol-mangling-version=hashed`. Rustc/environment flags: `[legacy] compile-flags: -Csymbol-mangling-version=legacy`, `[legacy-ok] compile-flags: -Zunstable-options -Csymbol-mangling-version=legacy`, `[hashed] compile-flags: -Csymbol-mangling-version=hashed`, `[hashed-ok] compile-flags: -Zunstable-options -Csymbol-mangling-version=hashed`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
