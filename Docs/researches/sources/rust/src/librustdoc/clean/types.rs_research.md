# Research: sources/rust/src/librustdoc/clean/types.rs

## Purpose

`types.rs` defines rustdoc's cleaned AST: the compact, renderer-facing representation produced by `clean/mod.rs` and consumed by rustdoc passes, HTML rendering, and JSON output. It models documented items, item kinds, attributes, generics, predicates, types, constants, impls, imports, macros, links, spans, primitives, and associated item constraints.

The file also supplies helper behavior for visibility, stability, deprecation, intra-doc links, stripped items, primitive lookup, type comparison for documentation, rendered constant expressions, and item traversal.

## Important APIs and Data Structures

`ItemId` identifies cleaned items as a normal `DefId`, an auto-trait impl, or a blanket impl. It provides conversion and local/krate helpers.

`Crate` stores the root module item plus external traits retained for rustdoc passes. `ExternalCrate` wraps a `CrateNum` and exposes crate source/name/root lookup, external documentation location discovery, root module mapping, primitive discovery, keywords, and attributes.

`Item` is a boxed wrapper around `ItemInner`. The split keeps `Vec<Item>` compact while storing name, `ItemKind`, `Attributes`, stability, `ItemId`, optional inline statement id, and cfg. Key methods expose docs, spans, attr spans, stability/deprecation, item type classification, fn headers, visibility, links, stripped status, and child-entry checks.

`ItemKind` enumerates every documented item shape: extern crates, imports, structs, unions, enums, functions, modules, type aliases, statics, traits, trait aliases, impls, placeholder impls, required/provided methods, fields, variants, foreign items, macros, proc macros, primitives, associated const/type items, stripped items, keywords, and attributes. `inner_items` exposes nested items for traversals.

`Attributes` stores doc fragments and other HIR attributes. It builds from HIR attrs, merges attributes, extracts doc aliases, and combines doc fragments into final markdown text.

Generic structures include `GenericBound`, `Lifetime`, `PreciseCapturingArg`, `WherePredicate`, `GenericParamDefKind`, `GenericParamDef`, and `Generics`. These support trait/outlives/use bounds, lifetime elision/static markers, associated equality predicates, type/lifetime/const params, synthetic params, defaults, and where predicates.

Type structures include `Type`, `QPathData`, `Path`, `PathSegment`, `GenericArg`, `GenericArgs`, `PolyTrait`, `BareFunctionDecl`, and `UnsafeBinderTy`. They represent source-like Rust type syntax, including paths, `dyn Trait`, generics, `Self`, primitives, function pointers, tuples, slices, arrays, pattern/field-of types, raw pointers, references, associated qualified paths, `_`, `impl Trait`, and unsafe binders.

Data item structures include `Struct`, `Union`, `VariantStruct`, `Enum`, `Variant`, `VariantKind`, `Discriminant`, `TypeAlias`, `TypeAliasInnerType`, `Static`, `Constant`, `ConstantKind`, `Term`, `Impl`, `ImplKind`, `Import`, `ImportKind`, `ImportSource`, `Macro`, `ProcMacro`, `AssocItemConstraint`, and `AssocItemConstraintKind`.

`PrimitiveType` represents builtin types beyond simple HIR primitives, including unit, tuple, array, slice, raw pointer, reference, function pointer, never, pattern types, and field-of types. It maps to symbols, simplified types for incoherent impl lookup, and primitive documentation modules.

## Control Flow

Most control flow in this file is method-based classification and conversion rather than a single pipeline.

`Item` methods derive behavior from `item_id`, `kind`, and attributes. Span lookup special-cases modules, blanket impls, auto impls, stripped items, and normal def ids. Visibility special-cases fake primitive/keyword/attribute items, enum variant fields, variants, impls, and associated items. Link rendering reads cached intra-doc link data and resolves page URLs plus fragments.

`Attributes::opt_doc_value` concatenates doc fragments with `add_doc_fragment`, then removes the trailing newline. `Attributes::from_hir_iter` delegates doc-fragment extraction to rustc resolve support.

`Type::is_doc_subtype_of` implements documentation-specific type compatibility. It strips borrowed refs when only one side is a reference, treats inferred types as wildcards, treats right-hand generics as wildcards but left-hand generics as not matching concrete types, assumes type aliases are equal because cache data cannot unwrap them, recursively compares compound types, and falls back to def-id equality.

`Type::sugared_async_return_type` expects an `impl Future<Output = T>`-style `ImplTrait` and extracts the associated output type. It panics if the shape does not match the compiler's async return encoding.

`PrimitiveType::primitive_locations` lazily scans external crates and the local crate for `rustc_doc_primitive` modules, preferring local definitions and trying not to let `core` override existing locations when another crate can provide a better rendered link.

`GenericArgs::constraints` exposes associated constraints uniformly. Angle-bracketed args return stored constraints, parenthesized `Fn` args synthesize an `Output = Ty` equality when an output exists, and return type notation yields none.

## Dependencies

This file depends on many rustc crates for identifiers, spans, HIR attributes, stability/deprecation, type-system visibility, primitive simplified types, ABI, variants, rendered constants, doc fragments, and session/source-map data.

Internal rustdoc dependencies include `clean::cfg::Cfg`, `clean::clean_middle_path`, `clean::inline`, `clean::utils`, `core::DocContext`, `formats::cache::Cache`, `formats::item_type::ItemType`, `html::format::HrefInfo`, `html::render::Context`, and intra-doc link URL fragments.

The test module `types/tests.rs` is compiled under `#[cfg(test)]` and exercises selected behavior in this file.

## Integration Points

`clean/mod.rs` constructs nearly all structures defined here. Subsequent rustdoc passes mutate or inspect them to strip items, propagate stability, collect links, compute cfg, synthesize impls, and prepare render data.

HTML integration appears in `Item::links`, `Item::link_names`, `Item::html_filename`, and `RenderedLink`. JSON output integration is indirect through the shared cleaned AST and item/type classification.

Compiler integration appears in methods that query `TyCtxt`: stability, const stability, deprecation, visibility, function headers, trait properties, primitive impls, crate names and locations, source spans, discriminant rendering, constant values, and external crate URL resolution.

Primitive and impl lookup integrate with `Cache::primitive_locations` and `TyCtxt::incoherent_impls`, enabling rustdoc to attach inherent impls for built-in types.

## Risks

Because `ItemKind` and `Type` are central enums, adding Rust language features requires updating construction, rendering, traversal, size assertions, and helper classification. Missing a branch can silently omit children or panic in rendering.

`Item` visibility and stability logic encode rustdoc-specific presentation rules that differ from compiler visibility in several places. Changes can expose `pub` where it should be inherited, hide associated visibility incorrectly, or misrepresent fake primitive/keyword items.

`Type::is_doc_subtype_of` is intentionally not semantic subtyping. It makes pragmatic assumptions about generics, inference, references, and type aliases. It is useful for documentation matching but risky if reused as a type-system predicate.

`Type::sugared_async_return_type` depends on the exact cleaned shape of async return types and panics on unexpected input.

`PrimitiveType::primitive_locations` uses a global `OnceCell`; the selected primitive location can be arbitrary when multiple crates define the same primitive docs, except for the explicit local/core preferences.

The size assertions indicate performance sensitivity. Enlarging hot structures such as `Item`, `ItemInner`, `ItemKind`, `Type`, `GenericArgs`, or `PathSegment` has memory and performance impact.

## Test and Build Signals

The companion `types/tests.rs` covers doc fragment unindent behavior through `Attributes::doc_value` and one `Type::is_doc_subtype_of` generic matching case.

Additional coverage comes from rustdoc UI, HTML, and JSON tests across the repository. Strong signals include stable rendered docs, correct intra-doc links, correct visibility/stability/deprecation labels, successful primitive page linking, no size assertion failures on 64-bit targets, and no panics from helper methods during rustdoc runs.

