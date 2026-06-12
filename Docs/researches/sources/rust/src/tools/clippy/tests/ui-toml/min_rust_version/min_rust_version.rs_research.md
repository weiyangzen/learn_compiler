# Research: sources/rust/src/tools/clippy/tests/ui-toml/min_rust_version/min_rust_version.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `min rust version` scenario.

## Important APIs/Data Structures
- `functions: \`option_as_ref_deref\`, \`match_like_matches\`, \`match_same_arms\`, \`match_same_arms2\`, \`manual_strip_msrv\`, \`check_index_refutable_slice\`, \`map_clone_suggest_copied\`, \`borrow_as_ptr\` and 2 more`
- `enums: \`E\`, \`Ep\``
- `crate/item attributes include \`allow(clippy::redundant_clone, clippy::unnecessary_operation, clippy::incompatib\`, \`warn(clippy::manual_non_exhaustive, clippy::borrow_as_ptr, clippy::manual_bits)\`, \`doc(hidden)\`, \`non_exhaustive\`, \`doc(hidden)\``
- `macro invocations include \`assert_eq\`, \`println\``
- `lint/config focus inferred as \`clippy::redundant_clone\`, \`clippy::unnecessary_operation\`, \`clippy::incompatible_msrv\`, \`clippy::manual_non_exhaustive\`, \`clippy::borrow_as_ptr\`, \`clippy::manual_bits\`, \`clippy::index_refutable_slice\`, \`min_rust_version\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use std::mem::{size_of, size_of_val}`
- `use std::ops::Deref`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`
- `Macro expansion can hide or shift spans; macro helper changes should be checked against all tests importing this file.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/min_rust_version/min_rust_version.rs`
- `extension: .rs`
- `line_count: 91`
- `byte_count: 1938`
- `functions: option_as_ref_deref, match_like_matches, match_same_arms, match_same_arms2, manual_strip_msrv, check_index_refutable_slice, map_clone_suggest_copied, borrow_as_ptr`
- `enums: E, Ep`
- `first_comment: user forgot to remove the marker`
