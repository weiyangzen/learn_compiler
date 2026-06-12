# Research: sources/rust/tests/ui/structs-enums/classes-cross-crate.rs

## Purpose

`sources/rust/tests/ui/structs-enums/classes-cross-crate.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, aux-build:cci_class_4.rs, key declarations include struct Dog, trait Noisy, fn simple_cross_crate and keeps the compiler behavior around `classes-cross-crate.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Dog`
- Trait declarations: `Noisy`
- Fn declarations: `simple_cross_crate`, `cross_crate`, `print_out`, `separate_impl`, `speak`, `make_speak`, `implement_traits`, `bark`, `dog`, `annoy_neighbors`, `multiple_types`, `cast_to_trait`, `main`
- Impl declarations: `Noisy for Cat`, `Dog`, `Noisy for Dog`
- Imported or linked items: `extern crate cci_class_4`, `use cci_class_4::*`
- Exercised APIs and mechanisms: runtime equality assertions, runtime assertions, stdout output.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `extern crate cci_class_4`, `use cci_class_4::*`
- Compiletest auxiliary dependencies: `aux-build:cci_class_4.rs`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: run-pass, aux-build:cci_class_4.rs
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
