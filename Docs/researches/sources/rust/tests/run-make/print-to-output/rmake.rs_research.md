# Research: sources/rust/tests/run-make/print-to-output/rmake.rs

## Purpose

`sources/rust/tests/run-make/print-to-output/rmake.rs` is the run-make harness for the `print-to-output` case, a run-make regression test for print to output. It drives compiler, linker, filesystem, and assertion steps for the local fixtures in this directory. Harness directives: `//@ needs-llvm-components: aarch64 arm avr bpf csky hexagon loongarch m68k mips msp430 nvptx powerpc riscv sparc systemz webassembly x86`. Harness calls observed: `rustc`, `run`.

## Important APIs/Data Structures

- Functions/entry points: `main`, `check`, `check_`.
- Data/module items: structs `Option`; enums none declared directly; statics `str`, `str`; modules none declared directly.
- Key macros: `assert_eq!`, `assert!`.
- Run-make helper imports: `rfs`, `rustc`, `target`.
- Harness APIs used in flow: `rustc`, `run`.

## Control Flow

It constructs one or more rustc invocations, applies crate types, flags, extern mappings, output names, or incremental/profile settings, then asserts success or failure. When the built binary is part of the signal, the harness executes it and treats process success/output as validation.

## Dependencies

- Standard library modules are used where the source imports `std` APIs for memory casts, atomics, files, paths, environment, or process assertions.
- Run-make support helpers: `rfs`, `rustc`, `target`.

## Integration Points

This is the integration driver for `print-to-output`. It connects the listed fixtures to rustc, native toolchains, generated artifacts, and assertions that encode the regression's expected compiler behavior.

## Risks

- The test may execute built artifacts, so cross-compilation, dynamic-library search paths, and host/target mismatches can invalidate the signal.

## Test/Build Signals

- Built binaries are expected to run successfully when `run(...)` is present.
