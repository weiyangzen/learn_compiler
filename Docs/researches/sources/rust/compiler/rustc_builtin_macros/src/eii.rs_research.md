# Research: sources/rust/compiler/rustc_builtin_macros/src/eii.rs

## Purpose
This file implements the built-in `#[eii]`, `#[unsafe_eii]`, `#[eii_declaration]`, and shared EII implementation attribute expansion logic. It rewrites externally implementable item declarations into an unsafe Rust foreign module plus a compiler-recognized public macro stub, and records attribute uses on functions or statics that implement an EII.

## Important APIs/data structures
The public entry points are `eii`, `unsafe_eii`, `eii_declaration`, and `eii_shared_macro`. Core AST payloads are `ast::EiiDecl` and `ast::EiiImpl`, stored on macro definitions, functions, and statics. Helper APIs include `name_for_impl_macro`, `filter_attrs_for_multiple_eii_attr`, `generate_default_func_impl`, `generate_foreign_item`, `generate_foreign_func`, `generate_foreign_static`, and `generate_attribute_macro_to_implement`.

## Control flow
`eii` and `unsafe_eii` delegate to `eii_`, which validates the annotated target, derives the implementation macro name, filters duplicate EII attributes, optionally wraps a default function implementation in `const _: () = { ... }`, emits a foreign item, and emits a public macro definition with `eii_declaration` metadata. `eii_declaration` validates that the target is a macro definition and parses the foreign item path plus optional `"unsafe"` marker. `eii_shared_macro` validates function or static targets and pushes an `EiiImpl` record, treating `#[... (default)]` specially.

## Dependencies
This module depends heavily on `rustc_ast` item, function, static, macro, token stream, and path types; `rustc_expand::base::ExtCtxt` and `Annotatable`; span hygiene via `rustc_span`; and EII diagnostics from `crate::errors`. It uses `rustc_ast_pretty::pprust::path_to_string` only for diagnostics.

## Integration points
`lib.rs` registers these functions as legacy built-in attributes. Generated foreign items are marked `rustc_eii_foreign_item`, and generated macro definitions are marked with `rustc_builtin_macro(eii_shared_macro)` plus `MacroDef.eii_declaration`, which later compiler phases can resolve against actual implementations. Default implementations use `known_eii_macro_resolution` to link to the generated foreign item immediately.

## Risks
The expansion relies on AST shape restrictions, especially rejecting EII declarations in statement position because default implementation resolution injects a `self::foreign_item` path inside a generated const block. Static support is deliberately narrower than functions: statics need explicit macro names, cannot have initializer expressions, warn/error for mutability, and reject multiple implementations. Hygiene and span handling are significant because generated macro definitions are public and should point diagnostics at user code.

## Test/build signals
There are no in-file tests. Build coverage comes from compiling `rustc_builtin_macros` and from UI tests that exercise `#[eii]`, `#[unsafe_eii]`, `#[eii_declaration]`, generated foreign items, and EII diagnostics. The most relevant local signal is that `lib.rs` registers all EII attributes, so missing symbols or changed AST fields fail crate compilation.
