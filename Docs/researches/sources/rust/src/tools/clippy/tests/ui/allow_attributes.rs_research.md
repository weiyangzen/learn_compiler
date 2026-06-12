# Research: sources/rust/src/tools/clippy/tests/ui/allow_attributes.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `allow attributes` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`ignore_external\`, \`a\`, \`ignore_proc_macro\`, \`a\`, \`ignore_inner_attr\`, \`msrv_1_81\`, \`msrv_1_80\`, \`deny_allow_attributes\``
- `structs: \`T1\`, \`T2\`, \`T3\`, \`T4\`, \`CfgT\`, \`Allowed\`, \`Expected\`, \`Spaced\` and 1 more`
- `crate/item attributes include \`allow(unused)\`, \`warn(clippy::allow_attributes)\`, \`no_main\`, \`allow(dead_code)\`, \`deny(clippy::needless_borrow)\`, \`warn(clippy::needless_borrow)\`, \`cfg_attr(panic = "unwind", allow(dead_code))\`, \`allow(clippy::allow_attributes, unused)\``
- `macro invocations include \`external\`, \`with_span\``
- `lint/config focus inferred as \`clippy::allow_attributes\`, \`clippy::needless_borrow\`, \`clippy::msrv\`, \`allow_attributes\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macros`
- `use proc_macros::{external, with_span}`
- `aux-build :proc_macros.rs`
- `aux-build :proc_macro_derive.rs`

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
- `Compiletest directives must still be honored: \`aux-build\`, \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/allow_attributes.rs`
- `extension: .rs`
- `line_count: 82`
- `byte_count: 1772`
- `functions: ignore_external, a, ignore_proc_macro, a, ignore_inner_attr, msrv_1_81, msrv_1_80, deny_allow_attributes`
- `structs: T1, T2, T3, T4, CfgT, Allowed, Expected, Spaced`
- `first_comment: Using clippy::needless_borrow just as a placeholder, it isn't relevant.`
