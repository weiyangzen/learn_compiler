# Research: sources/rust/src/tools/clippy/tests/ui/asm_syntax_not_x86.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `asm syntax not x86` scenario. Harness directives such as `ignore-target` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `crate/item attributes include \`warn(clippy::inline_asm_x86_intel_syntax)\`, \`warn(clippy::inline_asm_x86_att_syntax)\``
- `macro invocations include \`asm\`, \`global_asm\``
- `lint/config focus inferred as \`clippy::inline_asm_x86_intel_syntax\`, \`clippy::inline_asm_x86_att_syntax\`, \`asm_syntax_not_x86\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Unsafe or assembly syntax is part of the fixture, requiring target/feature gating to keep diagnostics deterministic.`

## Dependencies
- `use std::arch::{asm, global_asm}`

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
- `Compiletest directives must still be honored: \`ignore-target\`, \`needs-asm-support\`, \`check-pass\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/asm_syntax_not_x86.rs`
- `extension: .rs`
- `line_count: 26`
- `byte_count: 491`
- `functions: main`
