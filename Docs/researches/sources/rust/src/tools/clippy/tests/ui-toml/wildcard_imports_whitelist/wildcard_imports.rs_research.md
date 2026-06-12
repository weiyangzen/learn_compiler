# Research: sources/rust/src/tools/clippy/tests/ui-toml/wildcard_imports_whitelist/wildcard_imports.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `wildcard imports` scenario.

## Important APIs/Data Structures
- `functions: \`print\`, \`do_something\`, \`my_util_fn\`, \`main\``
- `crate/item attributes include \`warn(clippy::wildcard_imports)\``
- `lint/config focus inferred as \`clippy::wildcard_imports\`, \`wildcard_imports\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `use my_crate::utils::*`
- `use utils::*`
- `use utils_plus::*`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/wildcard_imports_whitelist/wildcard_imports.rs`
- `extension: .rs`
- `line_count: 26`
- `byte_count: 357`
- `functions: print, do_something, my_util_fn, main`
