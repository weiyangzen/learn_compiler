# Research: sources/rust/tests/ui/statics/static-mut-xc.rs

## Purpose

`sources/rust/tests/ui/statics/static-mut-xc.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, aux-build:static_mut_xc.rs, source note: Constants (static variables) can be used to match in patterns, but mutable statics cannot. This ensures that there's some form of error if this is, key declarations include static a, fn static_bound and keeps the compiler behavior around `static-mut-xc.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Static declarations: `a`
- Fn declarations: `static_bound`, `static_bound_set`, `run`, `main`
- Imported or linked items: `extern crate static_mut_xc`
- Exercised APIs and mechanisms: runtime equality assertions, mutable static.
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Crate attributes: `#![allow(non_upper_case_globals)]`
- Source-level dependencies: `extern crate static_mut_xc`
- Compiletest auxiliary dependencies: `aux-build:static_mut_xc.rs`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.
- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: run-pass, aux-build:static_mut_xc.rs
- Expected mode: run-pass execution test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `^ WARN creating a shared reference to mutable static [static_mut_refs]`, `^ WARN shared reference to mutable static [static_mut_refs]`, and `^ WARN mutable reference to mutable static [static_mut_refs]`.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
