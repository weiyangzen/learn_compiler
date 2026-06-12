# Research: sources/rust/src/tools/clippy/tests/ui/arithmetic_side_effects.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `arithmetic side effects` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`neg\`, \`neg\`, \`association_with_structures_should_not_trigger_the_lint\`, \`foo\`, \`hard_coded_allowed\`, \`const_ops_should_not_trigger_the_lint\`, \`non_overflowing_ops_or_ops_already_handled_by_the_compiler_should_not_trigger_the_lint\`, \`unknown_ops_or_runtime_ops_that_can_overflow\` and 22 more`
- `structs: \`Custom\`, \`Nothing\`, \`Baz\`, \`One\`, \`Two\`, \`Foo\``
- `enums: \`Foo\``
- `traits: \`Trait\``
- `impl blocks: \`core::ops::$_trait<$lhs> for $rhs\`, \`core::ops::$_trait<$lhs> for $rhs\`, \`core::ops::Neg for Custom\`, \`core::ops::Neg for &Custom\`, \`Trait for Foo\`, \`Foo\``
- `macros: \`impl_arith\`, \`impl_assign_arith\``
- `consts/statics: \`ONE\`, \`ZERO\`, \`ASSOC\`, \`ASSOC\`, \`_\`, \`_\`, \`_\`, \`_\` and 3 more`
- `crate/item attributes include \`feature(f128)\`, \`feature(f16)\`, \`allow(
    clippy::assign_op_pattern,
    clippy::erasing_op,
    clippy::identi\`, \`warn(clippy::arithmetic_side_effects)\`, \`derive(Clone, Copy)\`, \`derive(proc_macro_derive::ShadowDerive)\`, \`rustfmt::skip\``
- `macro invocations include \`todo\`, \`impl_arith\`, \`impl_assign_arith\``
- `lint/config focus inferred as \`clippy::assign_op_pattern\`, \`clippy::erasing_op\`, \`clippy::identity_op\`, \`clippy::no_effect\`, \`clippy::op_ref\`, \`clippy::unnecessary_owned_empty_strings\`, \`clippy::arithmetic_side_effects\`, \`arithmetic_side_effects\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macro_derive`
- `use core::num::{NonZero, Saturating, Wrapping}`
- `use core::time::Duration`
- `use core::ops::{AddAssign, DivAssign, MulAssign, RemAssign, SubAssign}`
- `use core::num::{NonZero, NonZeroU8}`
- `use core::ops::Add`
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
- `Compiletest directives must still be honored: \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/arithmetic_side_effects.rs`
- `extension: .rs`
- `line_count: 745`
- `byte_count: 17951`
- `functions: neg, neg, association_with_structures_should_not_trigger_the_lint, foo, hard_coded_allowed, const_ops_should_not_trigger_the_lint, non_overflowing_ops_or_ops_already_handled_by_the_compiler_should_not_trigger_the_lint, unknown_ops_or_runtime_ops_that_can_overflow`
- `structs: Custom, Nothing, Baz, One, Two, Foo`
- `enums: Foo`
- `traits: Trait`
- `impl blocks: core::ops::$_trait<$lhs> for $rhs, core::ops::$_trait<$lhs> for $rhs, core::ops::Neg for Custom, core::ops::Neg for &Custom, Trait for Foo, Foo`
- `macros: impl_arith, impl_assign_arith`
- `consts/statics: ONE, ZERO, ASSOC, ASSOC, _, _, _, _`
- `first_comment: Assign`
