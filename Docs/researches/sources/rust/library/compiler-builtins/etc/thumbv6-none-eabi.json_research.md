# Research: sources/rust/library/compiler-builtins/etc/thumbv6-none-eabi.json

## Purpose

This target specification defines a bare-metal Thumb ARMv6 EABI target for compiler-builtins testing.

## Important APIs/Data Structures

Important fields include `arch: arm`, `abi: eabi`, `llvm-target: thumbv6-none-eabi`, soft-float features, strict alignment, rust-lld linker settings, static relocation, abort panics, 32-bit pointer width, and custom assembly args.

## Control Flow

Rust tooling reads the JSON target spec during cross compilation. The values drive code generation, linker selection, atomics, panic strategy, and data layout.

## Dependencies

Dependencies are rustc custom target support, LLVM ARM backend support, and rust-lld.

## Integration Points

It integrates with no_std and embedded compiler-builtins test builds that need a target not necessarily built into rustc.

## Risks

Target JSON drift can cause incompatible object generation, wrong float ABI, missing atomics expectations, or linker failures.

## Test/Build Signals

Build signals are successful `--target etc/thumbv6-none-eabi.json` compiler-builtins builds and symbol-check runs with `--no-os` where applicable.
