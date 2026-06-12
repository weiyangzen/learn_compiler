# Research: sources/rust-clippy/clippy_lints/src/no_mangle_with_rust_abi.rs

## Purpose
Warns when a Rust-ABI function is annotated with `#[no_mangle]`, which often indicates an intended FFI export missing an explicit ABI.

## Important APIs/Data Structures
Defines `NO_MANGLE_WITH_RUST_ABI`. The pass inspects HIR `ItemKind::Fn`, parsed `AttributeKind::NoMangle`, `ExternAbi::Rust`, and source snippets before the `fn` keyword.

## Control Flow
`check_item` skips macro-generated functions, finds no-mangle attributes, confirms the signature still uses the default Rust ABI and the pre-`fn` snippet does not already contain `extern`, then suggests inserting either `extern "C"` or explicit `extern "Rust"` before `fn`.

## Dependencies
Uses HIR item and attribute metadata, rustc ABI representation, source snippets with applicability, and byte-position span construction.

## Integration Points
Applies directly to exported symbol definitions and complements rustc/Clippy FFI-safety diagnostics.

## Risks
Snippet inspection for existing `extern` is conservative and can be affected by unusual formatting or attributes. The preferred ABI is contextual, so suggestions are `MaybeIncorrect`.

## Test/Build Signals
Tests should include plain no-mangle functions, explicit `extern "C"`, explicit `extern "Rust"`, attribute spelling, macros, visibility variants, and insertion formatting.
