# Research: sources/rust/library/stdarch/crates/core_arch/src/powerpc/mod.rs

## Purpose
This file is the top-level PowerPC architecture module for `core_arch`. It wires together PowerPC macro helpers, Altivec intrinsics, VSX intrinsics, and a public `trap` intrinsic.

## Important APIs/Data Structures
- `pub(crate) mod macros` exposes helper macros to PowerPC submodules.
- Private submodules:
  - `altivec`
  - `vsx`
- Public re-exports:
  - `pub use self::altivec::*`
  - `pub use self::vsx::*`
- `pub unsafe fn trap() -> !` maps the PowerPC `TRAP` operation to `crate::intrinsics::abort()`.

## Control Flow
- Module initialization is purely compile-time module inclusion and re-export.
- `trap` has a single path: it calls the abort intrinsic and never returns.
- Test builds import `stdarch_test::assert_instr` so `trap` can be checked for the `trap` mnemonic.

## Dependencies
- Depends on sibling `altivec.rs`, `vsx.rs`, and `macros.rs`.
- Uses `crate::intrinsics::abort` for the non-returning trap implementation.
- Public API exposure is gated by `#[unstable(feature = "stdarch_powerpc", issue = "111145")]`.

## Integration Points
- This is the public aggregation point consumed by `core::arch::powerpc`.
- `powerpc64/mod.rs` re-exports this module wholesale, so changes here also affect PowerPC64 users.
- The `trap` wrapper integrates with architecture-level trap APIs across `stdarch`.

## Risks
- Re-export changes can alter the public intrinsic namespace for both `powerpc` and `powerpc64`.
- `trap` relies on backend lowering of `abort()` to the expected PowerPC trap instruction under tests.
- The module exposes unstable APIs, so feature-gate names and issue numbers must remain consistent with the rest of stdarch.

## Test/Build Signals
- `trap` has `#[cfg_attr(test, assert_instr(trap))]`.
- Most behavioral and codegen coverage lives in the re-exported `altivec` and `vsx` modules rather than here.
- A successful build confirms module paths and unstable re-exports line up with the architecture tree.
