# Research: sources/rust-clippy/clippy_lints/src/missing_doc.rs

## Purpose
Implements `MISSING_DOCS_IN_PRIVATE_ITEMS`, a restriction lint that enforces documentation on private documentable items, filling the gap left by rustc's public-item `missing_docs` lint.

## Important APIs/Data Structures
`MissingDoc` tracks configuration (`crate_items_only`, `allow_unused`) and traversal state: module depth, macro module depth, attribute depth, doc-hidden depth, automatically-derived depth, current body, and an optional required visibility module. `is_missing_docs` combines effective visibility and doc attribute checks.

## Control Flow
Attribute callbacks maintain suppression depth for `doc(hidden)` and derived code. Item callbacks skip hidden/derived/body contexts and non-documentable items, handle macro-created modules specially, and lint missing docs on modules, functions, types, constants, statics, macros, traits, aliases, and unions. Trait items, inherent impl items, fields, and variants are checked in their respective callbacks. Body callbacks prevent linting nested local items while inside function bodies.

## Dependencies
The lint depends on `effective_visibilities`, rustc privacy levels, HIR attributes, doc-hidden/proc-macro helpers, article/description text from rustc, and configuration in `Conf`.

## Integration Points
Constructed from Clippy config and registered with `impl_lint_pass!`. It integrates with rustdoc-like visibility semantics by skipping public reexported items and optionally focusing on crate-visible items.

## Risks
State management across nested modules, macro modules, attributes, and bodies is subtle; incorrect depth handling could over- or under-lint. Visibility semantics are sensitive to rustc privacy changes. It intentionally skips tests globally through `cx.tcx.sess.opts.test`.

## Test/Build Signals
Tests should cover private items, crate-visible items, public/reexported items, `doc(hidden)`, derive expansions, proc macros, macro-generated modules, fields including underscore-prefixed fields with config, variants, trait items, inherent impl items, and nested modules.
