# Research: sources/llvm-project/openmp/runtime/src/kmp_collapse.cpp

## Purpose

`kmp_collapse.cpp` implements the OpenMP runtime support for compiler-emitted collapsed loop nests. It covers rectangular loop-nest canonicalization and index remapping, plus static initialization for collapsed non-rectangular nests by expanding dependent bounds into a parallelepiped-like space and then mapping thread chunks back to original induction-variable bounds. It also contains specialized fast paths for two-dimensional lower and upper triangular matrix iteration spaces.

## Important APIs/Data Structures

The public C ABI exported here is `__kmpc_process_loop_nest_rectang`, `__kmpc_calc_original_ivs_rectang`, and `__kmpc_for_collapsed_init`. Internal helpers operate on the header-defined `bounds_info_t`, templated `bounds_infoXX_template<T>`, `bounds_info_internal_t`, `bounds_info_internalXX_template<T>`, `kmp_point_t`, and `kmp_iterations_t`.

Key helper families include `kmp_canonicalize_loop_nest`, `kmp_calculate_trip_count`, `kmp_fix_iv`, `kmp_ivs_eq`, `kmp_calc_one_iv*`, `kmp_process_loop_nest`, `kmp_calc_original_ivs_for_start`, `kmp_calc_original_ivs_for_chunk_end`, `kmp_calc_next_original_ivs`, and `kmp_calc_new_iv_from_original_ivs`. `CollapseAllocator<T>` provides small stack-backed temporary arrays and falls back to `__kmp_allocate`/`__kmp_free` for larger nests.

## Control Flow

Rectangular support first canonicalizes each loop comparison from `!=`, `<`, or `>` into `<=` or `>=`, checks zero step when consistency checking is enabled, computes per-level trip counts, and multiplies them into a total collapsed iteration count. Reverse mapping from a collapsed `new_iv` divides and mods by each level's trip count from inner to outer, then reconstructs original induction values in outer-to-inner order.

The non-rectangular path in `__kmpc_for_collapsed_init` canonicalizes original bounds, copies them into internal bounds, expands dependent bounds through `kmp_process_loop_nest`, and computes total work in the expanded space. It then determines the calling thread's team id and team size, handles recognized triangular loops directly, or otherwise searches deterministic chunks. For each candidate chunk it maps an expanded-space start/end to original-space IVs, advances through original-space points to avoid empty chunks, and returns `chunk_bounds_nest` with only `lb0`/`ub0` meaningful and `lb1`/`ub1` zeroed.

Triangular matrix handling identifies only canonical two-level `<=` nests with an outer `{0,0}:{N,0}` shape and inner lower-triangle or upper-triangle bounds. The handlers compute per-thread ranges using arithmetic-series counts and a Newton square-root approximation, then rewrite chunk bounds into one-dimensional per-level bounds.

## Dependencies

The file includes `kmp.h`, `kmp_error.h`, `kmp_i18n.h`, `kmp_itt.h`, `kmp_stats.h`, `kmp_str.h`, `kmp_collapse.h`, and conditionally `ompt-specific.h`. It depends on runtime allocation, team/thread state (`__kmp_threads`, `__kmp_tid_from_gtid`, `kmp_team_t`), environment consistency checks, tracing/assertion macros, and OpenMP runtime integer typedefs and `traits_t`.

## Integration Points

Compiler-generated OpenMP code calls these APIs for collapse transformations. `__kmpc_process_loop_nest_rectang` and `__kmpc_calc_original_ivs_rectang` serve rectangular collapsed loops, while `__kmpc_for_collapsed_init` is the static schedule initialization entry for non-rectangular collapsed loops. The file integrates with worksharing consistency tracking through `__kmp_push_workshare`, with the team model to split work among `t.t_nproc`, and with generated loop code through the `bounds_info_t` ABI layout.

## Risks

The implementation relies heavily on type-punning between generic and templated bounds layouts; ABI layout drift would be severe. Arithmetic can overflow or wrap in signed and unsigned bound calculations, and several comments call out unresolved overflow and formula concerns. Only 32-bit and 64-bit bound types are dispatched even though IV types may be 8 or 16 bit. Non-rectangular chunk-end calculation uses heuristics to avoid invalid or overlapping chunks, which makes boundary tests important. The triangular special cases assume very specific canonical shapes and use floating-point square-root approximation to derive integer boundaries.

## Test/Build Signals

Build signals include successful compilation under assertion, debug, OMPT, and lock/stat configurations because this file uses many runtime macros. Test signals should cover rectangular collapse with signed and unsigned 32/64-bit bounds, `<`, `<=`, `>`, `>=`, and `!=` canonicalization, zero-step consistency diagnostics, empty loops, dependent inner bounds, negative steps, small and large nest depths, triangular lower/upper forms, and multi-thread chunk coverage without gaps or overlaps.
