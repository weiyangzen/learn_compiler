# Research: sources/rust/library/stdarch/crates/core_arch/src/s390x/mod.rs

## Purpose
This file is the top-level s390x architecture module for `core_arch`. It exposes macro helpers and conditionally exports vector intrinsics when the target ABI supports vector registers.

## Important APIs/Data Structures
- `pub(crate) mod macros` exposes s390x vector helper macros.
- Conditional private submodule:
  - `vector`, enabled only when `not(target_abi = "softfloat")`.
- Conditional public re-export:
  - `pub use self::vector::*`, unstable under `stdarch_s390x`.

## Control Flow
- There is no runtime control flow. The file performs compile-time module inclusion based on the target ABI.
- The softfloat guard prevents vector APIs from being compiled when floating-point and vector register overlap makes vector extensions unavailable.

## Dependencies
- Depends on sibling `macros.rs`.
- Depends on sibling `vector.rs` only for non-softfloat targets.
- Public vector APIs are gated by `#[unstable(feature = "stdarch_s390x", issue = "130869")]`.

## Integration Points
- This module is the `core::arch::s390x` public entry point.
- It protects the architecture API surface from invalid vector exposure on softfloat ABI builds.
- The vector module uses the macro helpers exported here to define the detailed intrinsic surface.

## Risks
- The ABI guard is critical; exposing vector intrinsics under softfloat would violate the documented register-overlap constraint.
- Re-export-only structure means changes in `vector.rs` immediately alter the public s390x namespace.
- Two unstable issue numbers appear across the module and macro-generated impls, so feature-gate consistency should be monitored.

## Test/Build Signals
- The file has no local tests.
- Build coverage should include both softfloat and non-softfloat configurations to verify conditional module wiring.
- Vector instruction and behavior checks live in the gated `vector.rs` implementation.
