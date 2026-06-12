# Research: sources/rust/src/tools/clippy/tests/ui-toml/check_incompatible_msrv_in_tests/check_incompatible_msrv_in_tests.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `check incompatible msrv in tests` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\`, \`test\`, \`helper\``
- `crate/item attributes include \`warn(clippy::incompatible_msrv)\`, \`feature(custom_inner_attributes)\`, \`clippy::msrv = "1.3.0"\`, \`test\`, \`cfg(test)\``
- `lint/config focus inferred as \`clippy::incompatible_msrv\`, \`clippy::msrv\`, \`check_incompatible_msrv_in_tests\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `use std::thread::sleep`
- `use std::time::Duration`
- `use super::*`
- `compile-flags : --test`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`compile-flags\`, \`revisions\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/check_incompatible_msrv_in_tests/check_incompatible_msrv_in_tests.rs`
- `extension: .rs`
- `line_count: 31`
- `byte_count: 704`
- `functions: main, test, helper`
