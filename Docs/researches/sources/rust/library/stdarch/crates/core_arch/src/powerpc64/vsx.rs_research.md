# Research: sources/rust/library/stdarch/crates/core_arch/src/powerpc64/vsx.rs

## Purpose
This file implements PowerPC64 VSX load/store-with-length intrinsics for POWER9 vector hardware. It provides typed wrappers around LLVM `lxvl` and `stxvl` builtins.

## Important APIs/Data Structures
- LLVM bindings:
  - `llvm.ppc.vsx.lxvl`
  - `llvm.ppc.vsx.stxvl`
- Internal sealed traits:
  - `VectorXloads` maps pointer types to vector result types.
  - `VectorXstores` maps vector types to mutable pointer output types.
- Supported element types are `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, and `f32`.
- Public APIs:
  - `vec_xl_len<T>(p: T, len: usize) -> <T as VectorXloads>::Result`
  - `vec_xst_len<T>(v: T, a: <T as VectorXstores>::Out, l: usize)`

## Control Flow
- `vec_xl_len` dispatches to a trait implementation for the pointer type, casts the pointer to `*const u8`, shifts the length left by 56 bits, calls `lxvl`, and transmutes the vector result to the requested vector alias.
- `vec_xst_len` dispatches from the vector type, transmutes the vector to `vector_signed_int`, casts the destination pointer to `*mut u8`, shifts the length left by 56 bits, and calls `stxvl`.
- Macro-generated impls (`impl_vsx_loads!`, `impl_stores!`) provide the per-element-type overload matrix.

## Dependencies
- Imports PowerPC macros such as `t_t_l!` and shared PowerPC vector types from `crate::core_arch::powerpc`.
- Uses `crate::mem::transmute`.
- Requires `#[target_feature(enable = "power9-vector")]` for all load/store operations.
- Test instrumentation depends on `stdarch_test::assert_instr`.

## Integration Points
- Re-exported through `powerpc64/mod.rs` as part of `core::arch::powerpc64`.
- Uses the shared PowerPC vector aliases, so users can combine these length-based memory operations with Altivec and VSX vector arithmetic.
- The API mirrors PowerPC C intrinsics for variable-length vector load/store behavior.

## Risks
- The length is shifted into the operand format expected by LLVM/POWER9; an encoding mistake would silently address the wrong byte count.
- Safety depends on caller-provided pointer validity, length range, and element-size alignment constraints described in the docs.
- The sealed trait matrix currently omits 64-bit integer and double element loads/stores; extending it must match available ISA behavior.

## Test/Build Signals
- Internal `vec_lxvl` and `vec_stxvl` wrappers carry `assert_instr(lxvl)` and `assert_instr(stxvl)`.
- The file has no local value tests, so build and instruction-assertion coverage are the main signals.
- Target-feature gating should be validated on POWER9-vector-capable test configurations.
