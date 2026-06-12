# Research: sources/rust/compiler/rustc_public/src/target.rs

## Purpose
This module exposes target-machine facts needed by stable MIR consumers, especially endianness and pointer width.

## Important APIs/data structures
`MachineInfo` stores `endian: Endian` and `pointer_width: MachineSize`. `Endian` has `Little` and `Big`. `MachineSize` wraps a bit count and provides `bytes`, `bits`, `from_bits`, and `unsigned_int_max`.

## Control flow
`MachineInfo::target`, `target_endianness`, and `target_pointer_width` delegate to the compiler interface. `MachineSize` methods are pure arithmetic helpers; `unsigned_int_max` returns `None` for widths greater than 128 bits.

## Dependencies
The module depends on `serde` and compiler-interface `with`.

## Integration points
ABI layout, scalar sizing, allocation byte interpretation, and target-aware constant handling use this module.

## Risks
`MachineSize::bytes` truncates non-byte-aligned bit counts by integer division; callers should only use byte-aligned sizes where required. `unsigned_int_max` is limited to 128-bit integer masks.

## Test/build signals
Tests should check target query delegation, endian values, pointer width values, byte/bit conversion, and `unsigned_int_max` boundaries at 0, 1, 64, 128, and greater than 128 bits.
