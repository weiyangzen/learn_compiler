# Research: sources/rust/tests/run-make/mixing-libs/rmake.rs

## Purpose

`sources/rust/tests/run-make/mixing-libs/rmake.rs` is the run-make harness for the `mixing-libs` case, a linkage-format compatibility test for mixing libs. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ ignore-cross-compile`. It compiles or consumes local inputs `rlib.rs`, `dylib.rs`, `prog.rs`. It exercises crate-type selections `rlib`, `dylib`. Harness calls observed: `rustc`, `run`, `run_fail`, `remove_file`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Data/module items: structs none declared directly; enums none declared directly; statics `linking`; modules none declared directly.
- Run-make helper imports: `dynamic_lib_name`, `rfs`, `rustc`.
- Harness APIs used in flow: `rustc`, `run`, `run_fail`, `remove_file`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Run-make support helpers: `dynamic_lib_name`, `rfs`, `rustc`.
- Local same-test siblings include `dylib.rs`, `prog.rs`, `rlib.rs`.

## Integration Points

This is the integration driver for `mixing-libs`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Expected failures must fail through `run_fail`, often with checked exit codes or stderr fragments.
- Built binaries are expected to run successfully when `run(...)` is present.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
