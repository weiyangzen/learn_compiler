# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_cast.rs

## Purpose
Clippy UI regression fixture for `unnecessary_cast` with supporting coverage for `borrow_as_ptr`, `multiple_bound_locations`, `no_effect`. The file is 658 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_cast`, `borrow_as_ptr`, `multiple_bound_locations`, `no_effect`, `nonstandard_macro_braces`, `unnecessary_operation`, `cast_lossless`, `if_same_then_else`, `let_and_return`, `never_loop`, and 4 more.
- Crate attributes/directives include: `warn(clippy::unnecessary_cast)`, `@aux-build:extern_fake_libc.rs`.
- Functions: `owo`, `uwu`, `getpid`, `getpid_SAFE_TRUTH`, `aaa`, `bbb`, `main`, `issue_9380`, `issue_9563`, `issue_9562_non_literal`, `foo`, `issue_9603`, and 30 more.
- Types and traits: `Mat`, `Out`, `Wrap`, `MethodWrap`, `X`, `Y`, `Receiver`, `PowLike`, `PowLikeSingleImpl`.
- Modules/macros: `fake_libc`, `fixable`, `issue_16449_support`, `foo`, `bind_var`.
- Method-call surface under test includes: `as_ptr`, `as_mut_ptr`, `exp`, `pow`, `len`, `abs`, `powf`, `pow_like`, `view`, `id`, `wrap`, `take`, and 2 more.
- Macro-call surface includes: `macro_rules`, `foo`, `bind_var`, `vec`, `assert_eq`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `owo`, `uwu`, `getpid`, `getpid_SAFE_TRUTH`, `aaa`, and 36 more isolate individual cases; modules `fake_libc`, `fixable`, `issue_16449_support` group issue regressions or special environments; macros `foo`, `bind_var` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `extern_fake_libc`
- `std::primitive::u32 as UnsignedThirtyTwoBitInteger`
- `extern_fake_libc.rs`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.
- Unsafe-code examples must preserve safety-comment/doc placement and should not be simplified away.
- Broad fixture coverage means small source edits can affect many expected diagnostic spans.

## Test/build signals
- Compiletest directives: `@aux-build:extern_fake_libc.rs`.
- Expected diagnostics are encoded with 65 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
