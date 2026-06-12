# Research: sources/rust/src/tools/clippy/tests/ui-toml/pub_underscore_fields/pub_underscore_fields.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `pub underscore fields` scenario. Harness directives such as `revisions` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `structs: \`PubSuper\`, \`PubModVisibility\`, \`PrivateStructPubField\`, \`StructWithOneViolation\`, \`StructWithMultipleViolations\`, \`AnonymousFields\`, \`Empty1\`, \`Empty2\` and 4 more`
- `crate/item attributes include \`allow(unused)\`, \`warn(clippy::pub_underscore_fields)\`, \`doc(hidden)\`, \`allow\`, \`allow(clippy::pub_underscore_fields)\``
- `lint/config focus inferred as \`clippy::pub_underscore_fields\`, \`pub_underscore_fields\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `use std::marker::PhantomData`
- `use std::marker`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`revisions\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/pub_underscore_fields/pub_underscore_fields.rs`
- `extension: .rs`
- `line_count: 79`
- `byte_count: 2043`
- `functions: main`
- `structs: PubSuper, PubModVisibility, PrivateStructPubField, StructWithOneViolation, StructWithMultipleViolations, AnonymousFields, Empty1, Empty2`
- `first_comment: should handle structs with multiple violations`
