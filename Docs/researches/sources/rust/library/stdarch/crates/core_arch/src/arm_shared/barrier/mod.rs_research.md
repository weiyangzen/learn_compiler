# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/barrier/mod.rs

## Purpose

This file is the shared ARM barrier API dispatcher. It exposes ACLE-style `__dmb`, `__dsb`, and `__isb` intrinsics while selecting the appropriate marker types and implementation strategy for older CP15 targets, ARMv7/M-class targets, and AArch64/Arm64EC targets.

## Important APIs/Data Structures

- Public functions: `__dmb<A>`, `__dsb<A>`, and `__isb<A>`, each constrained by sealed traits from `arm_shared::sealed`.
- Conditional submodules: `cp15`, `common`, `not_mclass`, and `v8`.
- `dmb_dsb!` macro implements sealed `Dmb` and `Dsb` traits for marker argument types on dedicated-instruction targets.
- Extern intrinsics: `dmb`, `dsb`, and `isb`, linked to `llvm.aarch64.*` or `llvm.arm.*` names depending on target architecture.
- `arg` constants encode ACLE barrier immediates such as `SY = 15`, `ST = 14`, `LD = 13`, `ISH = 11`, and related domain/access combinations.

## Control Flow

At compile time, `cfg` conditions select which marker-type modules are included and re-exported. At runtime, the public barrier functions call the sealed trait method on the marker value; the method either invokes an LLVM barrier intrinsic with a constant immediate or, in the CP15 path, emits inline assembly in `cp15.rs`.

## Dependencies

The module depends on sealed traits declared in `arm_shared/mod.rs`, architecture-specific LLVM barrier intrinsics, and its child modules. Its comments reference ACLE sections for barrier semantics and supported architectures.

## Integration Points

`arm_shared/mod.rs` re-exports this module for both ARM and AArch64-family architecture modules. Marker types from child modules are the intended public arguments, preventing arbitrary integers from being passed to barrier intrinsics.

## Risks

- `cfg` mistakes can expose a marker type whose immediate is unsupported for the target profile.
- Barrier semantics are memory-model critical; a wrong immediate can weaken ordering guarantees.
- The sealed-trait pattern protects the API, but adding new marker types requires updates across child modules and `arg` constants.

## Test/Build Signals

There are no local unit tests. The strongest signals are cross-target builds and instruction-output tests elsewhere that instantiate `__dmb`, `__dsb`, or `__isb` with the marker types exported for each target.
