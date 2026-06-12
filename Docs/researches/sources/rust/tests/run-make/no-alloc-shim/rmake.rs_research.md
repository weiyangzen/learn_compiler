# Research: sources/rust/tests/run-make/no-alloc-shim/rmake.rs

## Purpose

`sources/rust/tests/run-make/no-alloc-shim/rmake.rs` is the run-make harness for the `no-alloc-shim` case, a negative or edge-case compiler behavior test for no alloc shim. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `foo.rs`, `foo.o`, `foo.rs`, `foo.o`. It exercises crate-type selections `bin`, `bin`. Harness calls observed: `rustc`, `cc`, `run`, `run_fail`, `shallow_find_files`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `cc`, `has_extension`, `has_prefix`, `run`, `rustc`, `shallow_find_files`.
- Harness APIs used in flow: `rustc`, `cc`, `run`, `run_fail`, `shallow_find_files`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. Native compilation or direct linker commands are interleaved with Rust compilation where the regression depends on external objects, archives, DLLs, or platform linkers. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `cc`, `has_extension`, `has_prefix`, `run`, `rustc`, `shallow_find_files`.
- Local same-test siblings include `foo.rs`.

## Integration Points

This is the integration driver for `no-alloc-shim`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
