# Research: sources/rustc_codegen_gcc/target_specs/m68k-unknown-linux-gnu.json

## Purpose

This target specification describes the m68k GNU/Linux cross-compilation target used by the GCC backend tests.

## Important APIs and Data Structures

Important data includes `arch = m68k`, `cpu = M68020`, big-endian layout, 32-bit pointers, Linux/GNU environment, dynamic linking, TLS, full relro, split debuginfo support, `_mcount`, and `max-atomic-width = 32`.

## Control Flow

rustc reads this JSON as a target description, configures ABI/data-layout assumptions, chooses linker names through test harness logic, and emits code for `m68k-unknown-linux-gnu`.

## Dependencies

It depends on rustc target JSON semantics, an m68k GCC toolchain, and qemu/chroot runtime support in the test harness.

## Integration Points

It integrates with `CG_GCC_TEST_TARGET`, `lang_tests.rs`, and `lang_tests_common.rs`, which add `/opt/m68k-unknown-linux-gnu/bin` to `PATH` and run binaries through `qemu-m68k-static`.

## Risks

Risks include incorrect big-endian data layout, unavailable 128-bit integer support, mismatched linker/runtime paths, and atomics wider than the target can implement.

## Test and Build Signals

Signals are successful compile/run tests with `--target m68k-unknown-linux-gnu` and expected exclusions for files that the harness marks unsupported on m68k.
