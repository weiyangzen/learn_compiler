# Research: sources/rust/src/tools/clippy/tests/ui/bit_masks.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `bit masks` scenario.

## Important APIs/Data Structures
- `functions: \`main\`, \`ineffective\`, \`unsigned\`, \`signed\`, \`bitand\`, \`eq\`, \`check\``
- `structs: \`Wrapper\``
- `impl blocks: \`std::ops::BitAnd<usize> for Wrapper\`, \`PartialEq<usize> for Wrapper\``
- `consts/statics: \`THREE_BITS\`, \`EVEN_MORE_REDIRECTION\``
- `crate/item attributes include \`warn(clippy::bad_bit_mask)\`, \`allow(
    clippy::ineffective_bit_mask,
    clippy::identity_op,
    clippy::no\`, \`warn(clippy::ineffective_bit_mask)\`, \`allow(clippy::bad_bit_mask, clippy::no_effect, clippy::unnecessary_operation)\``
- `lint/config focus inferred as \`clippy::bad_bit_mask\`, \`clippy::ineffective_bit_mask\`, \`clippy::identity_op\`, \`clippy::no_effect\`, \`clippy::unnecessary_operation\`, \`bit_masks\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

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
- `path: sources/rust/src/tools/clippy/tests/ui/bit_masks.rs`
- `extension: .rs`
- `line_count: 123`
- `byte_count: 2624`
- `functions: main, ineffective, unsigned, signed, bitand, eq, check`
- `structs: Wrapper`
- `impl blocks: std::ops::BitAnd<usize> for Wrapper, PartialEq<usize> for Wrapper`
- `consts/statics: THREE_BITS, EVEN_MORE_REDIRECTION`
- `first_comment: this also now works with constants`
