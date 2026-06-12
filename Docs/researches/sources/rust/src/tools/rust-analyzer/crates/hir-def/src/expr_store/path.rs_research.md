# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/path.rs

## Purpose

This file defines the HIR-side representation of paths used by the expression store. It models simple module paths, paths with generic arguments or type anchors, and synthetic lang-item paths used by desugarings. It also provides lightweight segment iteration and helpers for qualifiers, self-type detection, and special generic-argument forms.

## Important APIs/Data Structures

- `Path` is the top-level enum:
  - `BarePath(Interned<ModPath>)` stores the common no-generics/no-type-anchor case compactly.
  - `Normal(Box<NormalPath>)` stores paths with generic args and/or a type anchor.
  - `LangItem(LangItemTarget, Option<Name>)` represents compiler-known targets and optional associated names for desugaring.
- `NormalPath` contains `generic_args`, `type_anchor`, and `mod_path`.
- `GenericArgsParentheses` distinguishes ordinary generic args, return-type notation, and `Fn`-family parenthesized sugar.
- `GenericArgs` stores positional args, whether the first arg is an injected `Self` type, associated type bindings, and parenthesized form.
- `AssociatedTypeBinding` stores associated type name, optional generic args, optional assigned type, and bounds.
- `GenericArg` is a type, lifetime, or const argument.
- `PathSegments` and `PathSegment` provide read-only segment views pairing names with per-segment generic args.

## Control Flow

The file is mostly structural. Constructors convert known module paths into either `BarePath` or `Normal` depending on whether generic args are present. Accessors dispatch on the enum shape to expose path kind, type anchor, generic args, module path, and segment iterator.

`Path::qualifier` removes the final module-path segment. For bare paths it returns another bare path unless the path is a single identifier. For normal paths it also trims the generic-args array and preserves the type anchor. If the resulting qualifier has no type anchor and no generic args, it collapses back to `BarePath`; otherwise it remains `Normal`.

`Path::segments` returns a `PathSegments` view. For normal paths, each segment can expose matching `GenericArgs`; for bare paths and lang items, generic args are absent. `PathSegments` supports slicing-like helpers (`skip`, `take`, `strip_last`, `strip_last_two`) and iteration that zips names with generic args, padding missing generic args with `None`.

`GenericArgs::empty` and `GenericArgs::return_type_notation` build canonical empty argument sets with different parenthesized markers. `From<Name> for Path` creates a one-segment plain bare path.

## Dependencies

The file depends on `hir_expand::mod_path::{ModPath, PathKind}` and `hir_expand::name::Name` for canonical names and module-path kinds, `intern::Interned` for compact shared module paths, `lang_item::LangItemTarget` for desugared compiler-known paths, and type-ref IDs for type/lifetime/const generic arguments and associated type bounds.

## Integration Points

This representation is produced by path lowering and then embedded throughout HIR expressions, patterns, type refs, trait bounds, formatting desugarings, asm symbols, and control-flow desugarings that use lang items. The compact `BarePath` form matters because most paths have no generics or type anchor; the file includes a size assertion on 64-bit targets to catch accidental enum growth.

`Path::qualifier`, `segments`, and `is_self_type` are utility APIs for name resolution, type inference, pretty-printing, and IDE features. `GenericArgsParentheses` preserves syntax-origin distinctions that would otherwise be lost after desugaring `Fn(A) -> B` or return-type notation.

## Risks

The layout is intentionally optimized. Adding fields or variants can increase `Path` size and affect memory use across large projects. Any change to the invariant that `Path::Normal` only appears when generics or a type anchor exist must be coordinated with constructors, qualifier collapsing, path lowering, and consumers that use `generic_args().is_some()`.

The `generic_args` array is indexed by path segment. Consumers assume its length matches the module path length when present. Incorrect trimming or construction can misassociate generics with segments. The injected `Self` argument flag is semantically significant for qualified paths and must be respected by mapping/pretty-printing code.

Lang-item paths do not expose a `ModPath`; consumers that require module paths must handle `None` from `mod_path()`.

## Test/Build Signals

Tests should cover qualifier behavior for bare and normal paths, segment iteration with sparse generic args, self-type detection, return-type notation and `Fn` parenthesized sugar markers, associated type bindings, and lang-item path handling. Build signals should include downstream name-resolution, pretty-printing, and type-inference tests because this file defines shared path invariants.
