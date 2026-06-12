# Research: sources/rust/compiler/rustc_target/src/spec/base/avr.rs

## Purpose
Maps AVR target CPU/MCU names to ELF `EF_AVR_ARCH` flag values.

## Important APIs/Data Structures
The single API is `ef_avr_arch(target_cpu: &str) -> u32`. It returns constants from `object::elf`, including generic AVR families, many concrete ATtiny/ATmega/XMEGA devices, newer AVR DA/DB/DD/DU/EA/EB/SD families, and `0` for unknown CPUs.

## Control Flow
The function is a large `match` on CPU string. Known CPU names map to their architecture flag; the wildcard case returns zero for unspecified/generic code.

## Dependencies
Depends on `object::elf` for official ELF flag constants.

## Integration Points
Used when AVR target specs or object emission need the correct architecture bits in ELF headers so linkers can validate input compatibility.

## Risks
The table must track LLVM/device support. Incorrect mapping can cause linker rejection or, worse, objects marked as compatible with the wrong AVR ISA.

## Test/Build Signals
Signals include unit tests for representative CPU mappings, AVR object header checks, and linking multiple AVR objects for the same MCU.
