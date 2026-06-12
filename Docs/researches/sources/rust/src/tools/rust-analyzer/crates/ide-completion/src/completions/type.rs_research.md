# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/type.rs

## Purpose

This file completes names in type positions and provides inferred-type completions for type ascription sites. It filters scope entries based on the precise type location, such as generic type args, const args, bounds, impl targets, and associated type/const equality constraints.

## Important APIs/Data Structures

The main APIs are `complete_type_path` and `complete_ascribed_type`.

Important context types are `PathCompletionCtx`, `Qualified`, `TypeLocation`, and `TypeAscriptionTarget`. The implementation relies on HIR `ScopeDef`, `ModuleDef`, associated items, traits, type params, and `HirDisplay` for source-code rendering of inferred types.

## Control Flow

`complete_type_path` defines a `scope_def_applicable` predicate based on `TypeLocation`. It excludes value-only entries in type positions, allows consts only in const generic positions, controls lifetime completion in lifetime generic args, and filters `Self` in impl targets or `impl Trait`.

For qualified paths, it handles type anchors, module scopes, ADT/type-alias/builtin type associated items, traits, type params, and `Self`. Associated type shorthand candidates are added for qualified resolutions. Absolute paths add crate roots.

For unqualified paths, `TypeBound` and `ImplTrait` positions are restricted to traits and modules plus colon-capable keywords. Generic arguments inside trait bounds can offer associated type aliases with `=` once required generic params are filled. General type positions add type-like keywords, nameref keywords, type keywords, and applicable scope entries.

`complete_ascribed_type` only runs on trivial paths, obtains the inferred type from a let pattern, function parameter pattern, const expression, or return expression, and adds a rendered inferred type if it is known.

## Dependencies

The file depends on HIR display and scope APIs, syntax AST generic/bound structure, context location helpers, and `render::render_type_inference`.

## Integration Points

It is invoked from path completion when `PathKind::Type` is active. It uses location predicates implemented in `context.rs`, and its output is rendered through the normal completion accumulator.

## Risks

The highest-risk logic is location-sensitive filtering. Incorrect `TypeLocation` classification can suggest values in type positions, omit associated types, or offer consts where types are expected. The generic-arg index logic for associated type completion in trait bounds is also sensitive to syntax recovery and required-parameter counting.

## Test/Build Signals

This file has no local test module, so validation should use broader type completion tests: generic args, const generic args, type bounds, `impl Trait`, associated type equality, associated const equality, type ascription inference, type anchors, and qualified associated items.
