# Research: sources/rust/compiler/rustc_target/src/spec/base/arm_none.rs

## Purpose
Defines baseline options for 32-bit bare-metal Arm EABI/EABIHF targets.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. Important defaults include `rust-lld`, GNU LLD linker flavor, abort panics, static relocation model, disabled GDB debug scripts, always-on frame pointers, and `c_enum_min_bits: 8`.

## Control Flow
`opts` returns a `TargetOptions` literal tuned for resource-constrained no-std bare-metal targets.

## Dependencies
Uses spec enums for linker flavor, panic strategy, relocation model, and frame pointer behavior.

## Integration Points
Concrete `arm-none` and `thumb-none` target specs inherit these defaults before adding CPU/features/data layout.

## Risks
Defaults intentionally differ from Linux Arm, especially enum ABI and panic behavior. Changing frame pointer or debug script behavior affects debugging and linker-script safety.

## Test/Build Signals
Bare-metal Arm target builds, enum ABI/codegen tests, and no-std linker-script smoke tests are useful signals.
