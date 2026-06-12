# Research: sources/rust/src/tools/clippy/tests/ui/arc_with_non_send_sync.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `arc with non send sync` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`foo\`, \`issue11076\`, \`issue11232\`, \`main\``
- `crate/item attributes include \`warn(clippy::arc_with_non_send_sync)\`, \`allow(unused_variables)\`, \`macro_use\``
- `macro invocations include \`external\`, \`with_span\``
- `lint/config focus inferred as \`clippy::arc_with_non_send_sync\`, \`arc_with_non_send_sync\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `extern crate proc_macros`
- `use std::cell::RefCell`
- `use std::ptr::{null, null_mut}`
- `use std::sync::{Arc, Mutex}`
- `aux-build :proc_macros.rs`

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
- `Compiletest directives must still be honored: \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/arc_with_non_send_sync.rs`
- `extension: .rs`
- `line_count: 44`
- `byte_count: 980`
- `functions: foo, issue11076, issue11232, main`
- `first_comment: Should not lint - purposefully ignoring generic args.`
