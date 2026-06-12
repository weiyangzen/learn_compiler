# Research: sources/rust/src/tools/clippy/tests/ui/assign_ops.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `assign ops` scenario.

## Important APIs/Data Structures
- `functions: \`main\`, \`cow_add_assign\`, \`mul\`, \`mul_assign\`, \`non_constant\`, \`constant\`, \`constant\`, \`add\` and 2 more`
- `structs: \`Wrap\`, \`S\``
- `traits: \`Number\``
- `impl blocks: \`Mul<i64> for Wrap\`, \`MulAssign<i64> for Wrap\`, \`const NumberConstants for T\`, \`const std::ops::Add for S\`, \`const std::ops::AddAssign for S\``
- `consts/statics: \`ZERO\`, \`ONE\`, \`trait\`, \`fn\``
- `crate/item attributes include \`allow(clippy::useless_vec)\`, \`warn(clippy::assign_op_pattern)\`, \`feature(const_ops)\`, \`feature(const_trait_impl)\`, \`derive(Copy, Clone, Debug, PartialEq, Eq)\`, \`rustfmt::skip\``
- `macro invocations include \`vec\``
- `lint/config focus inferred as \`clippy::useless_vec\`, \`clippy::assign_op_pattern\`, \`assign_ops\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use std::num::Wrapping`
- `use std::ops::{Mul, MulAssign}`
- `use std::borrow::Cow`
- `use std::ops::{Add, AddAssign}`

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
- `path: sources/rust/src/tools/clippy/tests/ui/assign_ops.rs`
- `extension: .rs`
- `line_count: 139`
- `byte_count: 3145`
- `functions: main, cow_add_assign, mul, mul_assign, non_constant, constant, constant, add`
- `structs: Wrap, S`
- `traits: Number`
- `impl blocks: Mul<i64> for Wrap, MulAssign<i64> for Wrap, const NumberConstants for T, const std::ops::Add for S, const std::ops::AddAssign for S`
- `consts/statics: ZERO, ONE, trait, fn`
- `first_comment: Issue #9180`
