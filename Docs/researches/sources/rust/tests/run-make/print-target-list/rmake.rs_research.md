# Research: sources/rust/tests/run-make/print-target-list/rmake.rs

## Purpose

`sources/rust/tests/run-make/print-target-list/rmake.rs` is the run-make harness for the `print-target-list` case, a run-make regression test for print target list. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-llvm-components: aarch64 arm avr bpf csky hexagon loongarch m68k mips msp430 nvptx powerpc riscv sparc systemz webassembly x86`. Harness calls observed: `bare_rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`.
- Run-make helper imports: `bare_rustc`.
- Harness APIs used in flow: `bare_rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Run-make support helpers: `bare_rustc`.

## Integration Points

This is the integration driver for `print-target-list`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
