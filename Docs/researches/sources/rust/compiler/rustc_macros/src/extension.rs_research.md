# Research: sources/rust/compiler/rustc_macros/src/extension.rs

## Purpose

`extension.rs` implements the `#[extension(...)]` attribute macro, which turns an inherent-style `impl` block into both an extension trait declaration and an implementation of that trait for the target type.

## Important APIs and Data Structures

- `extension` is the proc-macro entry point.
- `ExtensionAttr` parses the macro argument as visibility, `trait`, and trait path.
- `Impl` parses an `impl` block into attributes, generics, self type, where clause, and items.
- `scrub_attrs` keeps only `#[doc]` and `#[must_use]` on generated trait items.
- `scrub_header` rewrites function signatures so patterns and mutable by-value receivers are valid in trait declarations.

## Control Flow

The macro parses the attribute and input impl block, maps each impl item to a trait item header, and emits the original outer impl attributes, a generated trait with method/const/type/macro declarations, and an `impl Trait for SelfTy` containing the original items. Function bodies are replaced by semicolons in the trait; constants and associated types drop defaults.

## Dependencies

It depends on `proc_macro2::Ident`, `quote`, and `syn` parsing for impl items, signatures, patterns, attributes, visibility, paths, generics, types, and where clauses.

## Integration Points

`rustc_macros::lib` exports this as `#[extension]`. Rustc crates use it to define extension traits near their implementations while keeping the trait name visible in macro arguments for searchability.

## Risks

Unsupported impl items fall into `unimplemented!()`, which can panic during macro expansion. Attribute scrubbing intentionally drops most attributes, so newly needed trait-item attributes must be added explicitly. Signature rewriting replaces complex argument patterns with synthetic `__argN` identifiers, which preserves type signatures but loses pattern names in trait docs.

## Test and Build Signals

Signals include expansion tests for methods, consts, associated types, macros, generics, where clauses, doc and must-use preservation, receiver mutability scrubbing, complex argument patterns, and compile-fail behavior for unsupported impl items.
