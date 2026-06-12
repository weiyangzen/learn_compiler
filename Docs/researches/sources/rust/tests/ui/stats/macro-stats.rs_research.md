# Research: sources/rust/tests/ui/stats/macro-stats.rs

## Purpose

`sources/rust/tests/ui/stats/macro-stats.rs` is a Rust UI-test source file for compiler statistics reporting. It acts as a check-pass compilation test, directives: check-pass, compile-flags: -Zmacro-stats, key declarations include const B1, struct E2, enum E1, trait Tr, fn test_foo and keeps the compiler behavior around `macro-stats.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `E2`, `U`, `Tr1`
- Enum declarations: `E1`
- Trait declarations: `Tr`
- Type declarations: `A`, `B`
- Const declarations: `B1`, `B2`, `S1`, `S2`
- Fn declarations: `test_foo`, `rustfmt_skip`, `opt`, `f`, `main`
- Macro declarations: `u32`, `none`, `long_name_that_fits_on_one_line`, `long_name_that_fits_on_one_line_`, `long_name_that_fits_on_one_line__`, `long_name_that_fits_on_one_line___`, `long_name_that_fits_on_one_line____`, `long_name_that_fits_on_one_line_____`, `long_name_that_doesnt_fit_on_one_line`, `trait_tys`, `impl_const`, `trait_impl_tys`, `foreign_item`, `n99`, `p`, `q`
- Impl declarations: `U`, `Tr for Tr1`
- Imported or linked items: `mod includes {`, `mod z1 {`, `mod z2 {`
- Exercised APIs and mechanisms: stdout output, macro definitions, source inclusion macro.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Macro expansion is part of the path through `u32`, `none`, `long_name_that_fits_on_one_line`, `long_name_that_fits_on_one_line_`, and `long_name_that_fits_on_one_line__`, so both the expanded code and span reporting matter. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `mod includes {`, `mod z1 {`, `mod z2 {`

## Integration Points

- Located under `tests/ui/stats`, so it is consumed by rustc compiletest as part of the UI suite for compiler statistics reporting.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: check-pass, compile-flags: -Zmacro-stats
- Expected mode: check-pass compilation test.
- Custom compile flags are part of the test surface and should be preserved when moving or minimizing the file.
