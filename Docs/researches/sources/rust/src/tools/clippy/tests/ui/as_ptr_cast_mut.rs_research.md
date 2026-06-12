# Research: sources/rust/src/tools/clippy/tests/ui/as_ptr_cast_mut.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `as ptr cast mut` scenario.

## Important APIs/Data Structures
- `functions: \`as_ptr\`, \`as_ptr\`, \`main\``
- `structs: \`MutPtrWrapper\`, \`Covariant\``
- `impl blocks: \`MutPtrWrapper\`, \`Covariant<T>\``
- `crate/item attributes include \`allow(unused)\`, \`warn(clippy::as_ptr_cast_mut)\`, \`allow(clippy::wrong_self_convention, clippy::unnecessary_cast)\``
- `macro invocations include \`ptr::addr_of_mut\``
- `lint/config focus inferred as \`clippy::as_ptr_cast_mut\`, \`clippy::wrong_self_convention\`, \`clippy::unnecessary_cast\`, \`as_ptr_cast_mut\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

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
- `path: sources/rust/src/tools/clippy/tests/ui/as_ptr_cast_mut.rs`
- `extension: .rs`
- `line_count: 38`
- `byte_count: 998`
- `functions: as_ptr, as_ptr, main`
- `structs: MutPtrWrapper, Covariant`
- `impl blocks: MutPtrWrapper, Covariant<T>`
