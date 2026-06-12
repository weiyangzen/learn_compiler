# Research: sources/rust/tests/ui/const-generics/associated-const-bindings/dyn-compat-symbol-mangling.rs

## Purpose
This Rust UI test covers associated const equality bindings, projection, and dyn-compatibility. It is a diagnostic regression fixture centered on `main`, `Trait`, `const` and expects diagnostics such as `symbol-name(_RMCs`, `demangling(<dyn sym[`, `demangling-alt(<dyn sym::Trait<N = 0>>)`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `Trait`, `const`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `dyn Trait<N = 0>`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; expected diagnostic annotations in `//~` comments; nightly feature gates: min_generic_const_args, rustc_attrs; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `build-fail`, `revisions: v0`, `[v0] compile-flags: -C symbol-mangling-version=v0`, `[v0] normalize-stderr: "sym\[.*?\]" -> "sym[HASH]"`. Revision-specific expectations are used for `v0`. Rustc invocation integration is visible through `[v0] compile-flags: -C symbol-mangling-version=v0`. Diagnostic matching integrates with `.stderr` baselines or inline `//~` annotations for `symbol-name(_RMCs`, `demangling(<dyn sym[`, `demangling-alt(<dyn sym::Trait<N = 0>>)`.

## Risks
diagnostic wording, spans, or error-code changes can require synchronized baseline updates; compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `build-fail`, `revisions: v0`, `[v0] compile-flags: -C symbol-mangling-version=v0`, `[v0] normalize-stderr: "sym\[.*?\]" -> "sym[HASH]"`. Feature gates: `min_generic_const_args`, `rustc_attrs`. Rustc/environment flags: `[v0] compile-flags: -C symbol-mangling-version=v0`. Expected errors: 3 unique diagnostic tokens, including `symbol-name(_RMCs`, `demangling(<dyn sym[`, `demangling-alt(<dyn sym::Trait<N = 0>>)`.
