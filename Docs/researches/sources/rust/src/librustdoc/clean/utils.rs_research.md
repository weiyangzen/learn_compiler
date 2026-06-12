# Research: sources/rust/src/librustdoc/clean/utils.rs

## Purpose
This file is a utility layer for converting compiler/HIR/ty data into rustdoc's cleaned representation. It builds the cleaned crate root, normalizes generic arguments and paths, formats constants and macro declarations for display, resolves imports and type paths, registers external references for later link generation, and exposes small predicates used throughout cleaning.

## Important APIs/data structures
- `krate(cx)` drives AST visitation, cleans the crate module, records `#[doc(masked)]` extern crates, appends synthetic primitive/keyword/attribute documentation items, and returns a `clean::Crate`.
- `clean_middle_generic_args`, `clean_middle_path`, and `clean_middle_generic_args_with_constraints` translate `rustc_middle::ty` generic arguments into `clean::GenericArgs`, including default-argument elision and parenthesized function-trait sugar.
- `resolve_type`, `register_res`, and `resolve_use_source` convert `Res`/`Path` values into cleaned types/import sources and populate external fully-qualified-name state through `inline::record_extern_fqn`.
- `print_const`, `print_evaluated_const`, and `print_const_with_custom_print_scalar` provide user-facing constant rendering, including optional underscore grouping for integer values.
- `display_macro_source` and `render_macro_arms` render declarative macro interfaces by preserving matchers and hiding macro bodies.
- `inherits_doc_hidden`, `has_doc_flag`, `should_ignore_res`, and `find_nearest_parent_module` provide visibility/doc-attribute helpers.

## Control flow
The crate-cleaning path starts in `krate`: it visits the AST with `RustdocVisitor`, calls `clean_doc_module`, scans top-level module children for masked extern crates, appends synthetic documentation items, and moves `external_traits` out of `DocContext`. Type and path utilities are called during later item cleaning: generic args are aligned with owner generics, optional self args are removed, defaults are elided until the first non-default, and each argument is lowered by kind. Constant display first tries compiler-rendered unevaluated constants or successful poly const evaluation, then applies scalar/type-specific formatting. Macro display walks token trees arm-by-arm and emits only matcher forms.

## Dependencies
The file depends heavily on rustc internals: `rustc_ast`, `rustc_hir`, `rustc_middle`, `rustc_metadata::rendered_const`, MIR constants, `TyCtxt`, `DefId`, and HIR attributes. It also depends on rustdoc-local modules such as `clean`, `clean::inline`, auto/blanket impl synthesis, macro matcher rendering, `DocContext`, `display::Joined`, and `formats::item_type::ItemType`.

## Integration points
`core::run_global_ctxt` calls `clean::krate` as the main conversion step. Cleaned paths and registered resolutions feed `formats::cache`, HTML link generation, and import rendering. `build_deref_target_impls` links associated deref targets to inlined external impl documentation. Constant/macro rendering is consumed by cleaned item displays and generated rustdoc pages. `DOC_RUST_LANG_ORG_VERSION` and `RUSTDOC_VERSION` are shared with lint/help messages and output metadata.

## Risks
Generic default elision is intentionally conservative and uses structural equality of interned args; changing it can alter public type rendering. `register_res` panics for unexpected `Res` variants, so callers must filter constructors and non-documentable resolutions. Macro rendering assumes specific token ordering around matchers and bodies. Const evaluation skips refs, ADT scalar values, and failed evaluations, which avoids misleading output but can produce less detailed docs. `inherits_doc_hidden` has special impl-block behavior that affects whether hidden state propagates.

## Test/build signals
This file has a local `#[cfg(test)] mod tests` and is exercised by `clean/utils/tests.rs` for integer underscore formatting. Broader signals come from rustdoc clean/render tests, doctest output tests, and compiler builds because the file uses unstable rustc internal APIs and many exhaustive matches over compiler data structures.
