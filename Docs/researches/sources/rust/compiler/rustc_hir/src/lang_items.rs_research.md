# Research: sources/rust/compiler/rustc_hir/src/lang_items.rs

## Purpose
Defines Rust HIR language-item metadata: the complete `LangItem` enum, the `LanguageItems` lookup collection, generic arity requirements, and curated lang-item groups for function traits and operators. These items are compiler-recognized hooks for traits, functions, associated items, and core runtime entry points.

## Important APIs/Data Structures
- `LanguageItems` stores `items: [Option<DefId>; variant_count::<LangItem>()]`, a reverse `FxIndexMap<DefId, LangItem>`, and public `missing: Vec<LangItem>`.
- `LanguageItems::{new,get,set,from_def_id,iter}` provide lookup and mutation. `set` enforces a `DefId` to `LangItem` bijection by panicking if one `DefId` is assigned to more than one lang item.
- `language_item_table!` generates `LangItem`, per-item getter methods on `LanguageItems`, and metadata methods `name`, `from_name`, `variant_name`, `target`, and `required_generics`.
- `GenericRequirement::{None,Minimum,Exact}` describes how many generic parameters a lang item must accept.
- Static slices `FN_TRAITS`, `OPERATORS`, and `BINARY_OPERATORS` provide compiler consumers with preselected lang-item families.

## Control Flow
Most behavior is macro-generated from the large lang item table. The table row format maps an enum variant to a symbol, getter name, `Target`, and `GenericRequirement`. `LangItem::from_u32` iterates generated discriminant checks rather than relying on dense enum layout. `LanguageItems::iter` enumerates the backing array and reconstructs variants with `from_u32`.

## Dependencies
Depends on `rustc_span` symbols (`sym`, `kw`) for attribute names, `DefId` for resolved definitions, `Target` and `MethodKind` for expected item shape, and rustc derive/macros for encoding, printing attributes, and stable hashing.

## Integration Points
Collection code elsewhere fills `LanguageItems`; later compiler stages use the generated getters, such as `deref_trait`, `sized_trait`, `panic_fn`, and runtime panic/drop hooks. Attribute validation uses `Target` and `GenericRequirement` to ensure a `#[lang = "..."]` item has the expected kind and arity. Weak lang item support extends `LangItem` in `weak_lang_items.rs`.

## Risks
The table is a single source of truth, so row mistakes can misclassify lang-item targets or generic arity globally. The backing array assumes `LangItem as usize` indexes stay compatible with `variant_count`. `set` panics on duplicate reverse mappings, which is intentional but can turn collection bugs into ICEs. `from_u32` returning `None` would break `iter`, which currently unwraps.

## Test/Build Signals
Compile-time signals include enum variant count, macro expansion, generated getter names, and stable-hash/encoding derivations. Behavior is indirectly covered by compiler tests requiring lang items, operator traits, panic hooks, async/coroutine hooks, and target validation. No direct unit tests are in this file.
