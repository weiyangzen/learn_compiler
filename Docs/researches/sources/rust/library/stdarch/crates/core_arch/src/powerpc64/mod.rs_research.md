# Research: sources/rust/library/stdarch/crates/core_arch/src/powerpc64/mod.rs

## Purpose
This file is the top-level PowerPC64 `core_arch` module. It layers PowerPC64-specific VSX intrinsics on top of the shared PowerPC intrinsic surface.

## Important APIs/Data Structures
- Private submodule:
  - `vsx`
- Public re-exports:
  - `pub use crate::core_arch::powerpc::*`
  - `pub use self::vsx::*`
- The module documentation references the 64-bit Power Architecture ELF V2 ABI.

## Control Flow
- There is no runtime logic. The file only includes `powerpc64/vsx.rs` and re-exports APIs.
- The re-export order makes the shared PowerPC APIs available alongside the extra PowerPC64 VSX functions.

## Dependencies
- Depends on `crate::core_arch::powerpc` for the base PowerPC intrinsic namespace.
- Depends on sibling `powerpc64/vsx.rs` for 64-bit-specific VSX load/store-with-length APIs.
- Public API exposure is gated by `#[unstable(feature = "stdarch_powerpc", issue = "111145")]`.

## Integration Points
- This is the module consumed by `core::arch::powerpc64`.
- It deliberately shares most functionality with `powerpc`, minimizing duplication between 32-bit and 64-bit PowerPC targets.
- PowerPC64-only APIs extend the shared namespace without creating a separate type universe.

## Risks
- Re-exporting all `powerpc` items means changes in the 32-bit module are inherited by `powerpc64`.
- Name collisions between shared PowerPC APIs and `powerpc64::vsx` additions would surface here.
- ABI assumptions come from the 64-bit Power Architecture environment, so exposing APIs on incompatible targets would be a build-configuration error.

## Test/Build Signals
- The file has no local tests.
- Build success verifies the cross-module re-export graph.
- Functional and codegen signals come from the shared PowerPC tests and from `powerpc64/vsx.rs` instruction assertions.
