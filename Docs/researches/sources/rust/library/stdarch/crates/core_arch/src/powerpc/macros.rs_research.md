# Research: sources/rust/library/stdarch/crates/core_arch/src/powerpc/macros.rs

## Purpose
This file centralizes macro helpers used by the PowerPC `core_arch` intrinsic modules. It reduces repetition when defining target-feature-gated wrappers, trait implementations for vector overloads, and conversions between Rust SIMD lane names and PowerPC vector type aliases.

## Important APIs/Data Structures
- `test_impl!` emits unsafe intrinsic wrapper functions with `#[target_feature(enable = "altivec")]` and optional `assert_instr` expectations for Altivec, VSX, and POWER9-vector codegen variants.
- `impl_vec_trait!` generates unstable trait implementations for overloaded vector operations, including unary, binary, bool-mask-compatible, and transmuting result forms.
- Type mapping macros:
  - `s_t_l!` maps SIMD vector type names such as `i32x4` or `f32x4` to PowerPC vector aliases.
  - `t_t_l!` maps scalar lane types to PowerPC vector aliases.
  - `t_t_s!` maps scalar lane types to portable SIMD vector names.
  - `t_u!` maps bool, signed, and float vector aliases to unsigned vector aliases.
  - `t_b!` maps numeric vector aliases to matching bool-mask vector aliases.
- The macros are re-exported with `pub(crate) use` for sibling PowerPC modules.

## Control Flow
- There is no runtime control flow. Macro expansion determines emitted wrappers and impls at compile time.
- Generated wrappers are shallow: they forward arguments to a lower-level function and sometimes `transmute` arguments or results to match overloaded public types.
- `test_impl!` selects instruction assertion attributes through `cfg_attr` predicates, allowing the same wrapper to have different expected mnemonics depending on active target features.

## Dependencies
- Generated code assumes PowerPC vector aliases such as `vector_unsigned_char`, `vector_signed_int`, and `vector_float` are in scope at expansion sites.
- Generated trait impls depend on `crate::mem::transmute` being available in the caller module.
- Test instrumentation depends on `stdarch_test::assert_instr` where the caller imports it.
- Stability metadata is tied to `#[unstable(feature = "stdarch_powerpc", issue = "111145")]`.

## Integration Points
- Used by PowerPC Altivec/VSX modules to define overloaded public intrinsic APIs without duplicating impl boilerplate.
- The mapping macros form the bridge between core SIMD primitive names and PowerPC ABI-facing vector aliases.
- `test_impl!` integrates source wrappers with the stdarch instruction-assertion test system.

## Risks
- The macros use pervasive `transmute`; incorrect type mapping would silently create layout-sensitive bugs.
- Instruction expectations are target-feature dependent, so adding or changing backend lowering can require updating the macro arms or expansion sites.
- Because these macros are generic code generators, small changes can affect many PowerPC intrinsics at once.

## Test/Build Signals
- The file has no local tests, but generated functions can carry `assert_instr` markers in downstream modules.
- Build failures in this file usually surface as macro expansion errors in `altivec.rs`, `vsx.rs`, or PowerPC64 VSX code.
- The `allow(unknown_lints, unused_macro_rules)` and crate-private exports indicate some macro arms exist for broad intrinsic coverage, not necessarily current local use.
