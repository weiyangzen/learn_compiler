# Research: sources/rust/library/stdarch/crates/core_arch/src/s390x/macros.rs

## Purpose
This file provides macro infrastructure for s390x vector intrinsics. It mirrors the PowerPC macro style but targets the s390x `vector` facility and includes 64-bit integer and double-precision vector mappings.

## Important APIs/Data Structures
- `test_impl!` generates unsafe wrappers with `#[target_feature(enable = "vector")]`, optional instruction assertions, optional target-feature-specific assertions, and optional result `transmute`.
- `impl_vec_trait!` generates unstable trait implementations for overloaded vector operations, including unary, binary, mask-compatible, bool-vector, and float-capable variants.
- Type mapping macros:
  - `s_t_l!` maps SIMD vector names to s390x vector aliases.
  - `l_t_t!` maps vector aliases to scalar lane types.
  - `t_t_l!` maps scalar lane types to vector aliases.
  - `t_t_s!` maps scalar lane types to SIMD vector names.
  - `t_u!` maps vector aliases to unsigned-vector aliases.
  - `t_b!` maps numeric vector aliases to bool-mask vector aliases.
- The macros are re-exported with `pub(crate) use` for the s390x vector module.

## Control Flow
- There is no runtime control flow in this file. Macro arms expand to wrappers or trait impls at compile time.
- Generated wrappers either forward directly to a lower-level function or transmute the function result to the public vector type.
- Target-feature-specific instruction assertions are selected through `cfg_attr(all(test, target_feature = ...), assert_instr(...))`.

## Dependencies
- Generated code expects s390x vector aliases such as `vector_signed_int`, `vector_unsigned_long_long`, `vector_double`, and bool vector aliases to be in scope.
- Generated trait impls depend on `transmute` being in scope at expansion sites.
- Test instrumentation depends on `assert_instr` imports in caller modules.
- Stability metadata uses `#[unstable(feature = "stdarch_s390x", issue = "135681")]`.

## Integration Points
- Intended for use by `s390x/vector.rs`, which is re-exported by `s390x/mod.rs` when softfloat is not active.
- Encodes the common overload pattern for C-style vector intrinsics in a Rust trait-based API.
- The type mapping macros provide a single source of truth for lane/vector conversions across s390x vector wrappers.

## Risks
- Widespread `transmute` use requires exact ABI/layout equivalence between mapped vector aliases.
- Macro mistakes can affect many generated intrinsics and produce errors far from this file.
- Conditional instruction assertions can miss regressions when target features are not enabled in the test configuration.

## Test/Build Signals
- The file deliberately allows unused macros/imports because not all vector tests or expansion sites may exist yet.
- It has no local tests; downstream generated wrappers carry the actual `assert_instr` checks.
- Build failures in `s390x/vector.rs` are the main signal for mapping or macro-arm regressions.
