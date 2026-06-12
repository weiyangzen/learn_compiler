# Research: sources/rust/src/tools/clippy/clippy_config/src/types.rs

## Purpose

`types.rs` defines custom data types used by Clippy configuration fields. It handles disallowed path entries, macro brace matchers, source item ordering options, underscore-field behavior, and inherent impl lint scope.

## Important APIs and Data Structures

Important types include `Rename`, `DisallowedPath`, `DisallowedPathWithoutReplacement`, `MatchLintBehaviour`, `MacroMatcher`, `SourceItemOrdering`, `SourceItemOrderingCategory`, `SourceItemOrderingModuleItemKind`, `SourceItemOrderingModuleItemGroupings`, `SourceItemOrderingTraitAssocItemKind`, `SourceItemOrderingTraitAssocItemKinds`, `SourceItemOrderingWithinModuleItemGroupings`, `PubUnderscoreFieldsBehaviour`, and `InherentImplLintScope`. `create_disallowed_map` resolves configured paths to rustc `DefId` and primitive-type maps.

## Control Flow

Serde implementations parse compact strings or structured tables, enforce replacement policy, and serialize canonical forms. `create_disallowed_map` splits paths, looks them up in a namespace, filters by definition kind, warns on invalid configured paths unless allowed, and returns lookup maps for lint checks.

## Dependencies

The module depends on serde, rustc HIR/middle/span/error structures, `clippy_utils::paths`, `FxHashMap`, `DefIdMap`, `Applicability`, and standard formatting/collection types.

## Integration Points

`conf.rs` uses these types for many `Conf` fields. Lints such as disallowed methods/types/macros/fields use `create_disallowed_map` to turn config text into efficient compiler-definition lookups and diagnostic amendments.

## Risks

Incorrect deserialization can reject existing `clippy.toml` files or silently alter semantics. Path resolution depends on loaded crates and namespaces, so diagnostics must avoid warning for genuinely unavailable optional crates. Custom serialization must remain compatible with configuration documentation generation.

## Test and Build Signals

Signals include successful config parsing for string and table forms, correct warnings for invalid disallowed paths, accurate replacement suggestions, and passing lints that consume source-item ordering and disallowed-path settings.
