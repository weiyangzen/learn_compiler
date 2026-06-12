# Research: sources/rust/src/tools/clippy/tests/ui-toml/missing_enforced_import_rename/conf_missing_enforced_import_rename.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `missing enforced import rename` scenario.

## Important APIs/Data Structures
- `functions: \`main\``
- `crate/item attributes include \`warn(clippy::missing_enforced_import_renames)\`, \`rustfmt::skip\``
- `lint/config focus inferred as \`clippy::missing_enforced_import_renames\`, \`missing_enforced_import_rename\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `use std::alloc as colla`
- `use std::option::Option as Maybe`
- `use std::process::{Child as Kid, exit as wrong_exit}`
- `use std::thread::sleep`
- `use std::{
    any::{type_name, Any},
    //~^ missing_enforced_import_renames
    clone,
    //~^ missing_enforced_import_renames
    sync :: Mutex,
    //~^ missing_enforced_import_renames
}`
- `use std::io::Write as _`
- `use std::collections::BTreeMap as OopsWrongRename`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/missing_enforced_import_rename/conf_missing_enforced_import_rename.rs`
- `extension: .rs`
- `line_count: 23`
- `byte_count: 609`
- `functions: main`
