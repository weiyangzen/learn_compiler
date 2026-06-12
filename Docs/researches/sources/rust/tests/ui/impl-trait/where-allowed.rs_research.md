# Research: sources/rust/tests/ui/impl-trait/where-allowed.rs

## Purpose

`sources/rust/tests/ui/impl-trait/where-allowed.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 255 lines and 7505 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, ... plus 2 more. Local comments note: ! A simple test for testing many permutations of allowedness of; ! impl Trait; Allowed. Compiletest directives in the file: `edition:2015..2021`. Inline diagnostic annotations expect 47 error; representative messages include `\`impl Trait\` is not allowed in \`fn\` pointer`; `\`impl Trait\` is not allowed in the parameters of \`Fn\` trait bounds`; `\`impl Trait\` is not allowed in the return type of \`Fn\` trait bounds`; `: type annotations needed`; `nested \`impl Trait\` is not allowed`; `... plus 13 more`.

## Important APIs and Data Structures

The source declares enum: `InEnum`, `InEnumGenericParamDefault`; fn: `in_parameters`, `in_return`, `in_adt_in_parameters`, `in_fn_parameter_in_parameters`, `in_fn_return_in_parameters`, `in_fn_parameter_in_return`, `in_fn_return_in_return`, `... plus 27 more`; impl: `DummyTrait`, `DummyType`, `PartialEq`, `impl`, `InInherentImplAdt`; struct: `InBraceStructField`, `InAdtInBraceStructField`, `InTupleStructField`, `DummyType`, `InInherentImplAdt`, `InStructGenericParamDefault`; trait: `InTraitDefnParameters`, `InTraitDefnReturn`, `DummyTrait`, `InTraitGenericParamDefault`; type: `Out`, `InTypeAlias`, `InReturnInTypeAlias`, `InTypeAliasGenericParamDefault`. Important attributes include `feature(impl_trait_in_fn_trait_return)`, `feature(custom_inner_attributes)`, `rustfmt::skip`, `expect(invalid_type_param_default)`. Relevant imports are `std::fmt::Debug`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

the named functions `in_parameters`, `in_return`, `in_adt_in_parameters`, `in_fn_parameter_in_parameters`, `in_fn_return_in_parameters`, `in_fn_parameter_in_return`, `in_fn_return_in_return`, `in_dyn_Fn_parameter_in_parameters`, `... plus 13 more` are type-checked even when the test has no meaningful runtime path. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::fmt::Debug`; compiletest configuration `edition:2015..2021`; unstable feature gates `feature(impl_trait_in_fn_trait_return)`, `feature(custom_inner_attributes)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, ... plus 2 more, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/where-allowed.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/where-allowed.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition:2015..2021`. Inline diagnostic annotations expect 47 error; representative messages include `\`impl Trait\` is not allowed in \`fn\` pointer`; `\`impl Trait\` is not allowed in the parameters of \`Fn\` trait bounds`; `\`impl Trait\` is not allowed in the return type of \`Fn\` trait bounds`; `: type annotations needed`; `nested \`impl Trait\` is not allowed`; `... plus 13 more`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
