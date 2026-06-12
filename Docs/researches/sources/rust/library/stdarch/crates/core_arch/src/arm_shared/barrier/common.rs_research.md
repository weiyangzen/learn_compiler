# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/barrier/common.rs

## Purpose

This file defines the `SY` barrier argument type for ARM architectures that use dedicated barrier instructions. `SY` represents full-system shareability with both read and write access types.

## Important APIs/Data Structures

- `pub struct SY;` is the marker type accepted by `__dmb`, `__dsb`, and `__isb`.
- `dmb_dsb!(SY);` implements the sealed DMB and DSB traits for this marker.
- A manual `Isb` implementation calls `super::isb(super::arg::SY)`.

## Control Flow

There is no runtime branching. Passing `SY` to the generic public barrier functions dispatches through sealed trait methods to the corresponding LLVM barrier intrinsic with the `SY` immediate value.

## Dependencies

The file depends on the `dmb_dsb!` macro and `isb`/`arg::SY` definitions from `barrier/mod.rs`. It also depends on the sealed traits in `arm_shared::sealed`.

## Integration Points

`barrier/mod.rs` includes and re-exports this file for AArch64, Arm64EC, ARMv7, and M-class configurations that use dedicated barrier instructions. This is the common argument set available across those architectures.

## Risks

- `SY` is a zero-sized marker type, so correctness depends on the sealed trait implementations mapping to the right immediate.
- The `dmb_dsb!` macro is defined only for some `cfg` paths; moving this file without that macro would break compilation.

## Test/Build Signals

There are no local tests. Build success under the dedicated-barrier target configurations verifies the macro expansion and sealed trait implementation.
