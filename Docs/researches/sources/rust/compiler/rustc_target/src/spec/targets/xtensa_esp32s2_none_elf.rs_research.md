# Research: sources/rust/compiler/rustc_target/src/spec/targets/xtensa_esp32s2_none_elf.rs

## Purpose
Defines the bare-metal Xtensa ESP32-S2 target. It is tier 3, no-std, no-host-tools, and is intended for `core`/firmware builds outside ESP-IDF.

## Important APIs/Data Structures
The constructor `pub(crate) fn target() -> Target` returns `Arch::Xtensa`, `llvm_target: "xtensa-none-elf"`, 32-bit pointer width, and the standard Xtensa data layout. Metadata describes "Xtensa ESP32-S2". Options set `vendor: "espressif"`, `cpu: "esp32s2"`, linker `xtensa-esp32s2-elf-gcc`, `max_atomic_width: Some(32)`, and `features: "+forced-atomics"`.

## Control Flow
The function directly builds the target and layers ESP32-S2-specific fields over `xtensa::opts()`. Unlike the ESP-IDF variant, it does not set OS, env, Unix family, or executable fields here.

## Dependencies
Depends on the common Xtensa base options and rustc target spec data structures. The `+forced-atomics` feature is interpreted by downstream codegen/target-feature handling.

## Integration Points
This target is selected for ESP32-S2 bare-metal builds and affects cfgs, linker driver selection, CPU tuning, and atomic lowering behavior. It integrates with no-std build systems that provide their own runtime/startup.

## Risks
`+forced-atomics` is a sensitive feature because ESP32-S2 lacks native atomics; incorrect runtime support can produce unsound atomic behavior. The external linker driver must be available. Any OS/env assumptions added here would conflict with the bare-metal target.

## Test/Build Signals
Signals include target JSON generation, no-std crate compilation, and firmware link tests with `xtensa-esp32s2-elf-gcc`. Atomic code should be part of target smoke testing because it depends on the forced-atomics path.
