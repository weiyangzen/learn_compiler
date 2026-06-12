# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/barrier/not_mclass.rs

## Purpose

This file defines barrier marker types available on ARMv7/v8 targets that are not M-class. These markers represent access and shareability domains beyond the universally available `SY` type.

## Important APIs/Data Structures

- Marker structs: `ST`, `ISH`, `ISHST`, `NSH`, `NSHST`, `OSH`, and `OSHST`.
- Each marker is wired with `dmb_dsb!(...)`, making it valid for `__dmb` and `__dsb`.
- The marker names correspond to ACLE barrier domains and access types: full-system store-only, inner-shareable, non-shareable, and outer-shareable variants.

## Control Flow

There is no local branching. The marker type selected by the caller determines, through sealed trait dispatch, which barrier immediate from `barrier/mod.rs::arg` is passed to the LLVM `dmb` or `dsb` intrinsic.

## Dependencies

The file depends on the `dmb_dsb!` macro and barrier `arg` constants from the parent module. It is compiled only when `barrier/mod.rs` enables the non-M-class path for AArch64, Arm64EC, or ARMv7.

## Integration Points

The marker structs are re-exported by `barrier/mod.rs` and then by `arm_shared/mod.rs`. They extend the argument set for public `__dmb` and `__dsb` calls on profiles that support these barrier scopes.

## Risks

- These markers intentionally do not implement `Isb`; treating them as ISB arguments would violate the parent API's documented restriction.
- Availability must exclude M-class targets, where these access-domain encodings are not part of the same supported set.

## Test/Build Signals

There are no local tests. Cross-compilation for v7/AArch64 and M-class targets should show these types present only on the intended profiles.
