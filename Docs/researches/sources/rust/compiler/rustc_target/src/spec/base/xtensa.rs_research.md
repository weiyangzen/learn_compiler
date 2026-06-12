# Research: sources/rust/compiler/rustc_target/src/spec/base/xtensa.rs

## Purpose
Defines common bare-metal Xtensa target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with `os: None`, little endian, 32-bit C int, GNU cc linker flavor, executable support, abort panics, static relocation, disabled GDB debug scripts, and disabled atomic CAS.

## Control Flow
Returns a target options literal.

## Dependencies
Uses `rustc_abi::Endian` and spec enums for linker flavor, OS, panic strategy, relocation model, and target options.

## Integration Points
Concrete Xtensa targets inherit these defaults and combine them with Xtensa ABI lowering from `callconv/xtensa.rs`.

## Risks
Atomic CAS disabled and static relocation are target-runtime assumptions. Linker flavor assumes a GNU-compatible Xtensa C toolchain.

## Test/Build Signals
Xtensa no-std build/link tests, atomic lowering checks, and ABI tests for `callconv/xtensa.rs` are relevant.
