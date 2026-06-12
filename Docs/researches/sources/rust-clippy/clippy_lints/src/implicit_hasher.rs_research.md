# Research: sources/rust-clippy/clippy_lints/src/implicit_hasher.rs

## Purpose

`implicit_hasher.rs` warns on exported functions and impls that expose `HashMap<K, V>` or `HashSet<T>` without a hasher parameter, implicitly fixing callers to the default hasher.

## Important APIs/Data Structures

The pass is `ImplicitHasher`. Core data structures are `ImplicitHasherType` for target `HashMap`/`HashSet` signatures, `ImplicitHasherTypeVisitor` for HIR type discovery, and `ImplicitHasherConstructorVisitor` for constructor replacements such as `HashMap::new` and `with_capacity`.

## Control Flow

`check_item` first skips non-exported items. For impls, it scans the self type, validates span context, computes where to insert `S: BuildHasher`, scans impl bodies for default-hasher constructors, and emits multipart suggestions. For functions, it scans input types, computes the function generic insertion point, scans the body for constructors, and suggests adding a hasher generic plus changing the target type to include `S`.

## Dependencies

Dependencies include effective visibility, HIR item/type/body visitors, `lower_ty`, type checking, diagnostic names for `HashMap` and `HashSet`, source-range mapping, snippet helpers, and ordered suggestion storage in `BTreeMap`.

## Integration Points

This pedantic lint integrates as a standalone late item lint. It is sensitive to public API shape and can suggest broader signature changes that affect callers.

## Risks

The source notes known false positives in constructor replacement and required external changes. Span calculations for generics insertion are source-text based, and suggestions may require adding `Default` when constructors are rewritten.

## Test/Build Signals

Tests should cover exported and private functions/impls, `HashMap` and `HashSet`, existing generics, constructor rewrites, no-constructor cases, aliases or fully qualified paths, methods inside impls, and suggestion applicability.
