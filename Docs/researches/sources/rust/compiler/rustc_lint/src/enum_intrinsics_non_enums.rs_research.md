# Research: sources/rust/compiler/rustc_lint/src/enum_intrinsics_non_enums.rs

## Purpose

`enum_intrinsics_non_enums.rs` prevents calls to enum-specific intrinsics such as `core::mem::discriminant` and `core::mem::variant_count` with definitely non-enum type parameters.

## Important APIs/Data Structures

The lint is `ENUM_INTRINSICS_NON_ENUMS`, implemented by `EnumIntrinsicsNonEnums`. Helper functions are `is_non_enum`, `enforce_mem_discriminant`, and `enforce_mem_variant_count`. Diagnostics are `EnumIntrinsicsMemDiscriminate` and `EnumIntrinsicsMemVariant`.

## Control Flow

`check_expr` matches call expressions whose callee is a resolved path. It resolves the callee definition and checks its diagnostic name. For `mem_discriminant`, it reads the first generic type argument from `node_args`, checks whether it is definitely not an enum and not generic, then emits a diagnostic using both the full call span and argument span. For `mem_variant_count`, it performs the same type check and emits at the call span.

## Dependencies

The pass depends on HIR calls, `LateContext::qpath_res`, typeck generic argument lookup, diagnostic item names `mem_discriminant` and `mem_variant_count`, and `TypeVisitableExt::has_param` to avoid linting generic cases.

## Integration Points

The lint integrates with standard library diagnostic names for enum intrinsics and the late-lint typeck context. It is deny-by-default, so diagnostics can affect compilation when triggered.

## Risks

The central risk is distinguishing definitely wrong non-enums from generic types that might be enums after monomorphization. The helper deliberately avoids warning when type parameters are present, so it favors false negatives over false positives.

## Test/Build Signals

Tests should cover primitive types, structs, enums, generic type parameters, `discriminant::<T>`, `variant_count::<T>`, and path aliases to the standard functions.
