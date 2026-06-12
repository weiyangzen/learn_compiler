# Research: sources/rust/tests/ui/symbol-names/foreign-types.rs

## Purpose
This Rust UI fixture covers symbol naming, mangling, and demangling output. It is a diagnostic test centered on `main`, `Check`, `ForeignType` and expects diagnostics such as `symbol-name(_RMCs`, `demangling(<foreign_types[`, `demangling-alt(<foreign_types::Check<foreign_types::ForeignType>>)`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Check`, `ForeignType`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Check<ForeignType>`.
- Attributes that shape the test surface: `rustc_dump_symbol_name`.
- The externally visible API is the generated symbol name stream, usually inspected through compile flags or comments that encode expected mangled/demangled forms.

## Control Flow
The file declares items that force monomorphization or symbol emission; compiletest/rustc then emits object, LLVM IR, or symbol-name output for comparison rather than relying on complex runtime flow.

## Dependencies
- Direct imports or extern crates: `std::marker::PointeeSized`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; inline diagnostic expectations; nightly feature gates: extern_types, sized_hierarchy, rustc_attrs; rustc symbol mangling, monomorphization, and codegen output.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `build-fail`, `compile-flags: -C symbol-mangling-version=v0`. Rustc invocation integration is visible through `compile-flags: -C symbol-mangling-version=v0`. Diagnostic matching integrates with inline `//~` annotations for `symbol-name(_RMCs`, `demangling(<foreign_types[`, `demangling-alt(<foreign_types::Check<foreign_types::ForeignType>>)`. Codegen integration matters because symbol names are observed after lowering and monomorphization, not just during type checking.

## Risks
diagnostic wording, spans, applicability, or error-code changes can require synchronized expectation updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; symbol output is sensitive to mangling-version defaults, codegen backend behavior, and monomorphization reachability.

## Test/Build Signals
Compiletest directives: `build-fail`, `compile-flags: -C symbol-mangling-version=v0`. Feature gates: `extern_types`, `sized_hierarchy`, `rustc_attrs`. Rustc/environment flags: `compile-flags: -C symbol-mangling-version=v0`. Expected errors: 3 unique diagnostic tokens, including `symbol-name(_RMCs`, `demangling(<foreign_types[`, `demangling-alt(<foreign_types::Check<foreign_types::ForeignType>>)`.
