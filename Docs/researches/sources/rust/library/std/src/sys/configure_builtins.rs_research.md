# Research: sources/rust/library/std/src/sys/configure_builtins.rs

## Purpose
Installs runtime initialization for compiler-builtins features that require dynamic CPU feature detection, currently aarch64 outline atomics/LSE.

## Important APIs/Data Structures
Defines `RUST_LSE_INIT`, a used global constructor function pointer placed in target-specific initialization sections when the cfg conditions require it.

## Control Flow
For aarch64 with outline atomics, without known LSE and without compiler-builtins C intrinsics, the constructor calls `arch::is_aarch64_feature_detected!("lse")`; if true, it calls external `__rust_enable_lse()`.

## Dependencies
Depends on `crate::arch`, compiler-builtins' `__rust_enable_lse`, and linker section conventions for Apple, Windows, and ELF.

## Integration Points
Runs before user constructors so compiler-builtins outline atomic routines can use LSE when available. It intentionally lives in `std` because CPU detection needs OS support.

## Risks
Linker section names and constructor priority must remain correct. Missing or duplicate initialization could affect atomic routine performance or behavior.

## Test/Build Signals
Build signals are the cfg predicates and emitted section attributes. Validation requires inspecting linked objects or running on aarch64 systems with and without LSE.
