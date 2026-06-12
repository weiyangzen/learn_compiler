# Research: sources/rust/src/tools/clippy/tests/ui-toml/mut_key/mut_key.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `mut key` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`clone\`, \`eq\`, \`hash\`, \`deref\`, \`should_not_take_this_arg\`, \`indirect\`, \`main\``
- `structs: \`Counted\`, \`ContainsCounted\``
- `impl blocks: \`Clone for Counted<T>\`, \`PartialEq for Counted<T>\`, \`Eq for Counted<T>\`, \`Hash for Counted<T>\`, \`Deref for Counted<T>\``
- `crate/item attributes include \`warn(clippy::mutable_key_type)\`, \`derive(Hash, PartialEq, Eq)\``
- `lint/config focus inferred as \`clippy::mutable_key_type\`, \`mut_key\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use std::cmp::{Eq, PartialEq}`
- `use std::collections::{HashMap, HashSet}`
- `use std::hash::{Hash, Hasher}`
- `use std::ops::Deref`
- `use std::sync::atomic::{AtomicUsize, Ordering}`
- `compile-flags : --crate-name mut_key`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`compile-flags\`, \`check-pass\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/mut_key/mut_key.rs`
- `extension: .rs`
- `line_count: 59`
- `byte_count: 1260`
- `functions: clone, eq, hash, deref, should_not_take_this_arg, indirect, main`
- `structs: Counted, ContainsCounted`
- `impl blocks: Clone for Counted<T>, PartialEq for Counted<T>, Eq for Counted<T>, Hash for Counted<T>, Deref for Counted<T>`
- `first_comment: This is not linted because \`"mut_key::Counted"\` is in`
