# Research: sources/rust/src/tools/clippy/clippy_lints/src/missing_doc.rs

## Purpose
Implements `MISSING_DOCS_IN_PRIVATE_ITEMS`, extending missing documentation enforcement to private or crate-visible items based on configuration.

## Important APIs/Data Structures
`MissingDoc` tracks config flags, module depth, macro module depth, attribute depth, `doc(hidden)` and `automatically_derived` nesting, active body, and required visibility scope. `is_missing_docs` combines effective visibility with doc-attribute detection.

## Control Flow
Attribute callbacks maintain hidden/derived state. Item callbacks skip unsupported kinds, main, underscore consts, derived impls, external expansions, and body-local items. Module entry/exit updates depth and macro-module visibility. Trait items, inherent impl items, fields, and variants are linted when visible enough and lacking doc attributes.

## Dependencies
Uses rustc HIR items, fields, variants, attributes, effective visibilities, privacy levels, `Visibility`, crate root IDs, Clippy doc-hidden/proc-macro helpers, and diagnostics.

## Integration Points
Constructed from `Conf` and registered via `impl_lint_pass!`; operates as a late lint over many HIR callbacks.

## Risks
Visibility rules are nuanced, especially with reexports, macro-generated modules, crate-only mode, and rustdoc behavior. Attribute-depth tracking must remain balanced to avoid suppressing unrelated items.

## Test/Build Signals
Tests should cover private/public/reexported items, crate-only mode, `doc(hidden)`, derived impls, modules from macros, fields including underscore names, enum variants, trait and inherent methods, body-local items, and test builds.
