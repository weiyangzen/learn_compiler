# Research: sources/llvm-project/openmp/runtime/src/kmp_sched.cpp

## Purpose

`kmp_sched.cpp` implements static scheduling initialization for the LLVM OpenMP runtime. Compiler-generated OpenMP code calls the exported `__kmpc_*_static_init_*` entrypoints to turn a loop's original bounds, increment, schedule kind, and chunk size into the lower bound, upper bound, stride, and last-iteration flag assigned to the current thread or team.

The file covers ordinary static worksharing loops, combined `distribute` plus parallel-loop constructs, and team-level static distribution used by composite distribute parallel loop constructs. It also emits optional statistics, debug traces, ITT loop metadata, and OMPT work/dispatch callbacks around those scheduling decisions.

## Important APIs and Data Structures

- `__kmp_for_static_init<T>` is the core template for `__kmpc_for_static_init_*`. It partitions one static loop across threads in the current team.
- `__kmp_dist_for_static_init<T>` is the core template for `__kmpc_dist_for_static_init_*`. It first partitions a distribute iteration space across teams and then partitions the selected team's chunk across threads.
- `__kmp_team_static_init<T>` is the core template for `__kmpc_team_static_init_*`. It assigns static chunks to teams for `dist_schedule(static, chunk)`.
- Exported C ABI wrappers instantiate those templates for signed and unsigned 32-bit and 64-bit iteration variables: `_4`, `_4u`, `_8`, and `_8u` variants for ordinary static loops, distribute static loops, and team static initialization.
- `traits_t<T>` supplies the signed and unsigned companion types used for arithmetic, debug format strings in `KMP_DEBUG` builds, and min/max values used when overflow correction is needed.
- `ident_t *loc` carries source-location and construct-kind metadata. The file uses it for consistency diagnostics, debug traces, ITT metadata, and OMPT workshare classification.
- `kmp_info_t`, `kmp_team_t`, and the global `__kmp_threads` table provide the current thread descriptor, team descriptor, team size, serialized state, master thread id, teams-region state, and number of OpenMP teams.
- Schedule values handled in the main switch include `kmp_sch_static`, `kmp_sch_static_chunked`, and `kmp_sch_static_balanced_chunked`; distribute schedule values above `kmp_ord_upper` are normalized to ordinary static schedule values.
- Runtime configuration and feature globals such as `__kmp_static`, `__kmp_env_consistency_check`, `ompt_enabled`, `ompt_callbacks`, `__itt_metadata_add_ptr`, and `__kmp_forkjoin_frames_mode` influence diagnostics, partition style, and tooling events.

## Control Flow

`__kmp_for_static_init<T>` starts by recording statistics timers, stripping monotonic and nonmonotonic schedule modifiers, validating pointer arguments, and looking up the current runtime thread. When OMPT is enabled, it identifies whether the workshare is a loop, sections construct, or distribute construct from `loc->flags`.

The function then runs optional consistency checks: it pushes a workshare record and reports an error when `incr == 0`. It handles zero-trip loops early by clearing `plastiter`, leaving the original bounds in place, storing `incr` as the stride, optionally sending an OMPT work-begin callback, and returning.

For nonzero-trip loops, the function determines whether it is handling a distribute-flavored static schedule or a normal worksharing schedule. It chooses the relevant thread id and team, handles serialized teams and one-thread teams as whole-loop assignments, and computes `trip_count` with separate formulas for increments of `1`, `-1`, positive increments, and negative increments.

The main scheduling switch assigns the current thread's bounds:

- `kmp_sch_static` uses the runtime static policy. Balanced mode gives each thread `trip_count / nth` iterations plus one extra for early thread ids. Greedy mode gives each thread a rounded-up block and clips the upper bound to the original loop end.
- `kmp_sch_static_chunked` normalizes invalid chunks to one, caps chunks at `trip_count`, computes the number of chunks, assigns the first chunk for the current thread, and sets `pstride` so the compiler can advance to later chunks assigned to the same thread.
- `kmp_sch_static_balanced_chunked` computes a per-thread rounded-up span, aligns it to the chunk multiple, clips the assigned upper bound, and marks the thread containing the final chunk as `plastiter`.

After bounds are assigned, `__kmp_for_static_init<T>` optionally reports ITT loop metadata, emits debug traces, triggers OMPT work and dispatch callbacks, records iteration statistics, and returns.

`__kmp_dist_for_static_init<T>` follows a two-level flow. It validates that execution is inside a teams construct, skips serialized teams wrappers until it reaches the real teams state, reads `nteams` and `team_id`, and computes the global trip count. If the trip count is no larger than the number of teams, only primary threads of early teams receive one iteration. Otherwise, it first assigns each team a balanced or greedy distribute chunk and stores that team's upper distribute bound in `pupperDist`.

Once the team chunk is known, `__kmp_dist_for_static_init<T>` recomputes the trip count for the team's chunk and partitions that chunk across threads using either `kmp_sch_static` or `kmp_sch_static_chunked`. The `plastiter` flag remains true only when both the team owns the global last chunk and the thread owns the local last chunk. The function finishes with debug tracing, optional OMPT work and dispatch callbacks for distribute chunks, and statistics accounting.

`__kmp_team_static_init<T>` handles team-only chunk distribution. It validates the loop increment and loop direction under consistency checking, reads `nteams` and `team_id`, computes the trip count, normalizes the chunk to at least one, assigns the first chunk for the current team, computes the team stride as `chunk * incr * nteams`, marks the team that owns the last chunk, and clips the upper bound to the original loop upper bound.

The `extern "C"` section exposes typed wrappers. Each wrapper performs no scheduling logic itself; it forwards to the matching template instantiation and passes `OMPT_GET_RETURN_ADDRESS(0)` when OMPT optional support is compiled in. Team static wrappers also assert `__kmp_init_serial`.

## Dependencies

This source includes runtime-local headers `kmp.h`, `kmp_error.h`, `kmp_i18n.h`, `kmp_itt.h`, `kmp_stats.h`, and `kmp_str.h`. When OMPT support is enabled it also includes `ompt-specific.h`.

The scheduling logic depends on runtime declarations and macros supplied by those headers: `kmp_int32`, `kmp_uint32`, `kmp_int64`, `kmp_uint64`, `ident_t`, `kmp_info_t`, `kmp_team_t`, schedule constants, `traits_t<T>`, `__kmp_threads`, `__kmp_tid_from_gtid`, `__kmp_assert_valid_gtid`, `KMP_DEBUG_ASSERT`, `KMP_ASSERT2`, `KMP_COMPARE_AND_STORE_ACQ8`, and tracing/statistics macros.

Diagnostics depend on the consistency-check machinery (`__kmp_env_consistency_check`, `__kmp_push_workshare`, `__kmp_error_construct`) and internationalized messages such as `kmp_i18n_msg_CnsLoopIncrZeroProhibited`, `kmp_i18n_msg_CnsIterationRangeTooLarge`, `kmp_i18n_msg_CnsLoopIncrIllegal`, and `OmptOutdatedWorkshare`.

Tooling dependencies are guarded by feature macros. ITT metadata requires `USE_ITT_BUILD` state and callbacks. OMPT callbacks require `OMPT_SUPPORT` and `OMPT_OPTIONAL`, `ompt_enabled`, `ompt_callbacks`, team/task info lookups, dispatch chunk construction, and return-address capture.

## Integration Points

The primary integration point is the compiler-facing OpenMP runtime ABI. Generated code passes loop bounds by pointer to functions such as `__kmpc_for_static_init_4`, `__kmpc_for_static_init_8u`, `__kmpc_dist_for_static_init_4`, and `__kmpc_team_static_init_8`. The functions mutate those pointed-to bounds and stride values so the generated loop body executes only the current thread's or team's assigned iterations.

The file integrates with team and thread runtime state through `__kmp_threads[gtid]`, `th->th.th_team`, `team->t.t_nproc`, `team->t.t_serialized`, `team->t.t_master_tid`, `team->t.t_parent`, `th->th.th_team_nproc`, and `th->th.th_teams_size.nteams`. Correct scheduling depends on those fields matching the current parallel, serialized, or teams context.

It integrates with the global static scheduling policy through `__kmp_static`, choosing balanced or greedy behavior for plain static schedules and distribute team chunks.

It integrates with diagnostics and debugging by pushing workshare context, reporting illegal increments or iteration ranges, emitting `KE_TRACE` and `KD_TRACE` messages, and formatting type-specific trace strings through `__kmp_str_format` and `__kmp_str_free`.

It integrates with tooling through ITT loop metadata and OMPT callbacks. OMPT observers receive work-begin events and dispatch events for loop, sections, and distribute chunks. ITT receives static loop metadata from the master thread when the build and fork/join frame mode permit it.

It integrates with statistics collection through `KMP_COUNT_BLOCK`, partitioned timers, `KMP_COUNT_VALUE`, and the `KMP_STATS_LOOP_END` macro, which derives the executed iteration count from the final per-thread bounds and increment.

## Risks

- Bound arithmetic is overflow-sensitive. The code uses unsigned companion types and clips upper bounds, but changes to trip-count formulas, casts, or min/max correction paths can break large iteration spaces or negative increments.
- The `plastiter` flag is subtle. For distribute parallel loops it represents the conjunction of the team owning the global last chunk and the thread owning the local last chunk. Simplifying that logic can mis-handle `lastprivate` and related compiler-generated code.
- Serialized parallel regions and one-thread teams intentionally return whole-loop assignments. Changes to those early returns can affect nested or serialized OpenMP regions.
- Distribute handling depends on distinguishing schedule values above `kmp_ord_upper` and on walking past serialized teams wrappers. Incorrect team selection can assign chunks using the wrong `nteams` or `team_id`.
- Static balanced and greedy policies are runtime-configurable through `__kmp_static`. Changing defaults or assuming one policy can alter observable chunk ownership, which may affect tests that inspect iteration-to-thread mapping.
- Chunk normalization differs by schedule path. Some paths cap chunks at `trip_count`, some only force `chunk >= 1`, and balanced-chunked assumes chunk arithmetic suitable for its alignment expression. Unifying those paths without care can change semantics.
- Tooling callbacks are coupled to computed bounds. OMPT dispatch chunks and ITT metadata must match the actual assigned iteration space, including zero-trip and distribute cases.
- Consistency checks are optional. Assertions and diagnostics may disappear in production builds, so runtime correctness cannot rely on those checks to prevent invalid inputs.

## Test and Build Signals

Useful build signals include OpenMP runtime builds with and without `KMP_DEBUG`, `KMP_STATS_ENABLED`, `USE_ITT_BUILD`, and optional OMPT support. Typed wrapper coverage should compile all signed and unsigned 32-bit and 64-bit instantiations.

Useful runtime tests should cover static balanced and static greedy policies, chunked static loops, balanced chunked loops, zero-trip loops, positive and negative increments, increments larger than one, trip counts smaller than the number of threads, trip counts not divisible by the number of threads, and large bounds near integer limits.

Teams and distribute tests should cover `distribute parallel for`, `dist_schedule(static, chunk)`, serialized teams wrappers, more teams than iterations, more iterations than teams, primary-thread-only team assignments, and `lastprivate` behavior that depends on `plastiter`.

Tooling signals should include OMPT work and dispatch callbacks for static loop, sections, and distribute constructs, plus ITT metadata when enabled. Statistics-enabled builds should verify iteration counts reported by `KMP_STATS_LOOP_END` match the final assigned bounds.

For this research pass, no build or test command was run; the file was inspected directly.
