# Research: sources/rust/tests/run-make/msvc-incremental-full-link-info/rmake.rs

## Purpose

`sources/rust/tests/run-make/msvc-incremental-full-link-info/rmake.rs` is the run-make harness for the `msvc-incremental-full-link-info` case, a MSVC-specific linker regression test for msvc incremental full link info. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ only-msvc`. It compiles or consumes local inputs `main.rs`. Notable rustc/linker flags include `-Clinker=link.exe`, `-Clinker-flavor=msvc`, `-Clink-dead-code`, `-Cdebuginfo=2`, `-Dlinker_messages`, `-Wlinker_info`. Harness calls observed: `bare_rustc`, `run`, `assert_stderr_contains`, `remove_file`.

## Important APIs/Data Structures

- Functions/entry points: `incremental_rustc`, `main`.
- Run-make helper imports: `bare_rustc`.
- Harness APIs used in flow: `bare_rustc`, `run`, `assert_stderr_contains`, `remove_file`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation. Failure cases are explicit: `run_fail` and assertion helpers check exit codes, stderr/stdout fragments, or generated artifact sets.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `bare_rustc`.
- Local same-test siblings include `main.rs`.

## Integration Points

This is the integration driver for `msvc-incremental-full-link-info`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- Platform specificity is high; linker names, stdout/stderr routing, and import-library behavior differ between MSVC, lld-link, and GNU-style tools.
- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.
- Diagnostics are part of the contract; wording or classification changes can break the test even when compilation behavior is otherwise correct.
- Filesystem state is part of the scenario, so stale artifacts or path normalization changes can mask the intended regression.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
- Compiler/linker diagnostics are validated through stderr assertions.
- Generated artifact presence, absence, and naming are checked through filesystem probes.
