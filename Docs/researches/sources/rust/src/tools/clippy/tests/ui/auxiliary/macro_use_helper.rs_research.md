# Research: sources/rust/src/tools/clippy/tests/ui/auxiliary/macro_use_helper.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `macro use helper` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `structs: \`Tardis\``
- `macros: \`pub_macro\`, \`inner_mod_macro\`, \`function_macro\`, \`ty_macro\`, \`pub_in_private_macro\``
- `crate/item attributes include \`macro_export\`, \`macro_export\`, \`allow(dead_code)\`, \`macro_export\`, \`macro_export\`, \`macro_export\``
- `lint/config focus inferred as \`macro_use_helper\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate macro_rules`
- `aux-build :macro_rules.rs`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`
- `Referenced from primary tests through \`aux-build\` or crate imports, so its API surface must stay compatible with those call sites.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/auxiliary/macro_use_helper.rs`
- `extension: .rs`
- `line_count: 61`
- `byte_count: 1000`
- `structs: Tardis`
- `macros: pub_macro, inner_mod_macro, function_macro, ty_macro, pub_in_private_macro`
- `first_comment: STMT`
