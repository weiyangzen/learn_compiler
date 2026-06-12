# Research: sources/rust/compiler/rustc_lint/src/unqualified_local_imports.rs

## Purpose

This file defines the unstable `unqualified_local_imports` lint. It warns when a `use` item imports something from the local crate without starting the path with `self::`, `super::`, or `crate::`, supporting rustfmt import grouping that distinguishes local imports from external crate imports.

## Important APIs and Data Structures

- `UNQUALIFIED_LOCAL_IMPORTS`: allow-by-default lint gated by the `unqualified_local_imports` feature.
- `UnqualifiedLocalImports`: late lint pass.
- `UnqualifiedLocalImportsDiag`: diagnostic payload imported as `lints::UnqualifiedLocalImportsDiag`.

## Control Flow

`check_item` filters to HIR `ItemKind::Use`. It determines whether either the type namespace or value namespace resolution points to a local `DefId`. Non-local imports return early. For local imports, it checks the first path segment and returns if the path is empty or already begins with `self`, `super`, or `crate`.

The pass then finds the enclosing item. If the import is inside a function or method, it returns to avoid noisy warnings for local enum variant imports and similar local-use patterns. Otherwise it emits the lint at the first segment span.

## Dependencies

The pass depends on resolved HIR use paths, namespace resolution in `path.res`, local `DefId` classification, keyword symbols from `rustc_span::kw`, and HIR parent item lookup.

## Integration Points

The lint integrates after name resolution and type checking through the late lint pass framework. Its behavior is explicitly tied to rustfmt's unstable `group_imports = "StdExternalCrate"` style and to the compiler feature gate declared in the lint metadata.

## Risks

The lint intentionally ignores function-local imports, trading strictness for noise reduction. It also only emits for resolved local definitions; unresolved paths, globs represented with empty segments, and macro-produced or unusual imports may not warn. Namespace handling must remain aligned with HIR use resolution.

## Test/Build Signals

Tests should cover local module imports without qualification, qualified `self::`/`super::`/`crate::` imports, external crate imports, type namespace and value namespace imports, glob imports, aliases, and function-local use items. Build sensitivity is low but includes HIR `UsePath` and resolution structure changes.
