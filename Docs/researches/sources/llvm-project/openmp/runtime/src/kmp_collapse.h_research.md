# Research: sources/llvm-project/openmp/runtime/src/kmp_collapse.h

## Purpose

`kmp_collapse.h` declares the ABI and shared data layouts for OpenMP collapsed loop handling. It defines how compiler-generated code describes loop bounds and how the runtime returns canonicalized trip counts, original induction variables, and per-thread chunk bounds for rectangular and non-rectangular collapse support.

## Important APIs/Data Structures

The header defines `kmp_index_t` for loop-nest levels and `kmp_loop_nest_iv_t` for collapsed iteration-space indices. `comparison_t` represents source comparisons, `loop_type_t` distinguishes IV and bound widths/signs, and `nested_loop_type_t` names recognized special shapes.

`bounds_infoXX_template<T>` is the typed representation used internally for a single loop level. `bounds_info_t` is the same-size public interface shape with 64-bit storage fields. Both carry `loop_type`, `loop_iv_type`, `comparison`, `outer_iv`, affine lower and upper bound coefficients (`lb0/lb1`, `ub0/ub1`), signed step, and `trip_count`. `bounds_info_internalXX_template<T>` and `bounds_info_internal_t` add span metadata and a `loop_bounds_adjusted` flag for non-rectangular processing.

The public ABI declarations are `__kmpc_process_loop_nest_rectang`, `__kmpc_calc_original_ivs_rectang`, and `__kmpc_for_collapsed_init`.

## Control Flow

The header itself has no executable control flow, but it documents the intended runtime sequence. Rectangular loop users pass a per-thread `bounds_info_t` array to `__kmpc_process_loop_nest_rectang`, which may canonicalize comparisons and fills trip counts. Later, `__kmpc_calc_original_ivs_rectang` maps a collapsed IV back to original IV values. Non-rectangular users call `__kmpc_for_collapsed_init`, which canonicalizes bounds, computes a deterministic static chunk, and fills `chunk_bounds_nest`.

## Dependencies

The header includes `<type_traits>` and assumes OpenMP runtime typedefs such as `kmp_int32`, `kmp_uint64`, `kmp_int64`, `ident_t`, and `traits_t` have been provided by enclosing runtime headers before inclusion. Its ABI is tightly coupled to `kmp_collapse.cpp`, which reinterpret-casts `bounds_info_t` to typed template variants.

## Integration Points

This file is the contract between compiler-generated OpenMP collapse code and the runtime implementation. Generated code must fill the affine bound fields according to the documented layout, allocate the bounds array per thread, and cast returned `kmp_uint64` IV values back to the original IV type. The non-rectangular init contract currently says `chunk_bounds_nest` only uses `lb0` and `ub0`, with `lb1` and `ub1` set to zero.

## Risks

The public and templated structures must remain layout-compatible; field reordering or type-size changes can break runtime casts. The enum spelling `nested_loop_type_unkown` is ABI-visible inside this code and should not be casually renamed. Comments note that 8- and 16-bit IVs are represented through 32- or 64-bit bound types, so generated code must set `loop_type` and `loop_iv_type` correctly. The documented non-rectangular chunk-bound contract may change, so downstream code should not infer more than the stated `lb0`/`ub0` behavior.

## Test/Build Signals

Build signals include successful inclusion from `kmp_collapse.cpp` and any generated or runtime source that sees `kmp.h` first. Tests should validate ABI size/layout assumptions for `bounds_info_t` against typed variants, enum values used by generated code, rectangular process/remap APIs, and non-rectangular chunk initialization with per-thread bounds arrays.
