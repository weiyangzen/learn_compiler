# Research: sources/rust/src/tools/clippy/tests/ui-toml/strict_non_send_fields_in_send_ty/test.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `strict non send fields in send ty` scenario.

## Important APIs/Data Structures
- `functions: \`main\``
- `structs: \`NoGeneric\`, \`MultiField\`, \`HeuristicTest\``
- `enums: \`MyOption\``
- `crate/item attributes include \`warn(clippy::non_send_fields_in_send_ty)\`, \`feature(extern_types)\``
- `lint/config focus inferred as \`clippy::non_send_fields_in_send_ty\`, \`strict_non_send_fields_in_send_ty\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Unsafe or assembly syntax is part of the fixture, requiring target/feature gating to keep diagnostics deterministic.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use std::rc::Rc`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/strict_non_send_fields_in_send_ty/test.rs`
- `extension: .rs`
- `line_count: 47`
- `byte_count: 949`
- `functions: main`
- `structs: NoGeneric, MultiField, HeuristicTest`
- `enums: MyOption`
- `first_comment: Basic tests should not be affected`
