# Research: sources/llvm-project/openmp/runtime/src/kmp_dispatch.h

## Purpose

`kmp_dispatch.h` declares and defines the core template structures and low-level helpers used by the OpenMP runtime dispatch implementation. It is the shared contract between typed loop dispatch algorithms, ordered-loop helpers, and optional hierarchical scheduling.

The header keeps template dispatch state layout compatible with the non-template runtime structures declared elsewhere. It also provides inline atomic wrappers and spin-wait helpers used by `kmp_dispatch.cpp` and hierarchical scheduling code.

## Important APIs and Data Structures

- `dispatch_private_infoXX_template<T>` stores per-thread loop state: lower and upper bounds, stride, trip count, chunk and schedule parameters, ordered lower and upper counters, static-steal locks, and optional weighted-iteration metadata.
- `dispatch_private_info_template<T>` wraps the private state in an aligned union with `dispatch_private_info64_t`, adds `schedule`, `flags`, `steal_flag`, ordered bookkeeping, nested-buffer links, type size, optional hierarchical parent/id fields, and consistency-check workshare state.
- `dispatch_shared_infoXX_template<T>` stores team-shared iteration counters: `iteration`, `num_done`, and `ordered_iteration`.
- `dispatch_shared_info_template<T>` wraps shared state in a union with `dispatch_shared_info64_t` and adds dispatch buffer index, doacross flags, optional hierarchical scheduler pointer, and optional hwloc padding.
- `__kmp_dispatch_init_algorithm<T>` and `__kmp_dispatch_next_algorithm<T>` are extern template declarations implemented in `kmp_dispatch.cpp`.
- `__kmp_dispatch_deo<UT>` and `__kmp_dispatch_dxo<UT>` implement ordered-loop enter and exit handling.
- `test_then_add`, `test_then_inc_acq`, `test_then_inc`, and `compare_and_swap` wrap 32-bit and 64-bit runtime atomic primitives.
- `__kmp_wait<UT>` is a spin/yield wait loop parameterized by a predicate such as `__kmp_ge` or `__kmp_eq`.
- `__kmp_pow` and `__kmp_dispatch_guided_remaining` support guided analytical scheduling calculations.
- `guided_int_param` and `guided_flt_param` define the guided iterative decay constants.

## Control Flow

Typed dispatch starts with code in `kmp_dispatch.cpp` filling a `dispatch_private_info_template<T>` and corresponding `dispatch_shared_info_template<T>`. The header's layout definitions determine where schedule algorithms store chunk sizes, counts, ordered bounds, and static-steal metadata.

For ordered loops, `__kmp_dispatch_deo` looks up the current thread's active private/shared dispatch buffers, optionally pushes an ordered sync construct for consistency checking, and waits until `ordered_iteration` reaches the chunk's `ordered_lower`. `__kmp_dispatch_dxo` optionally pops that sync construct, checks for duplicate ordered nesting, increments `ordered_bumped`, and atomically advances `ordered_iteration`.

The atomic helper templates select the correct 32-bit or 64-bit primitive for counter increments, additions, and compare-and-swap. The general templates are intentionally not implemented for arbitrary types, forcing use only with supported dispatch counter widths.

`__kmp_wait` initializes tooling synchronization markers and backoff state, repeatedly tests a volatile spinner with a predicate, and uses runtime yield/spin policy until the predicate succeeds.

## Dependencies

The header includes `kmp.h`, `kmp_error.h`, `kmp_i18n.h`, `kmp_itt.h`, `kmp_stats.h`, and `kmp_str.h`. OMPT headers are included when `OMPT_SUPPORT` is enabled. On Windows x86, `<float.h>` is included for floating-point control support used by dispatch code.

It depends on runtime definitions for `traits_t<T>`, `sched_type`, `kmp_sched_flags_t`, `dispatch_private_info*`, `dispatch_shared_info*`, `kmp_info_t`, `kmp_team_t`, atomic macros, memory barriers, tracing, ITT sync markers, and consistency-check construct functions.

Optional hierarchical scheduling is represented through forward declarations of `kmp_hier_t<T>` and `kmp_hier_top_unit_t<T>`.

## Integration Points

`kmp_dispatch.cpp` is the primary implementation consumer. `kmp_dispatch_hier.h` also consumes the state structures and wait helpers to coordinate per-topology-unit scheduling.

The layout must remain compatible with the untyped dispatch structures used in `kmp.h` and embedded in thread/team dispatch buffers. The implementation checks this with build assertions in `kmp_dispatch.cpp`.

Consistency-check integration goes through `kmp_error.h` for ordered sync push/pop and error construction. Tooling integration goes through ITT synchronization macros and optional OMPT includes. Static-steal integration depends on lock and atomic fields in the private template.

## Risks

- Structure layout is ABI- and implementation-sensitive. Alignment, union size, field order, and conditional fields must continue matching the runtime's non-template dispatch buffers.
- `volatile` and atomic helper usage is deliberate. Replacing them with ordinary reads/writes can break synchronization between workers.
- The general atomic templates are declarations only; accidentally using unsupported types can produce link or compile failures.
- Ordered-loop state is split between private and shared buffers. Misinterpreting `ordered_lower`, `ordered_upper`, and `ordered_iteration` can cause ordered sections to run out of order or deadlock.
- Feature-gated fields for static stealing, hierarchical scheduling, hwloc padding, OMPT, and Windows can cause platform-specific layout or compile failures.

## Test and Build Signals

Build signals should include configurations with static stealing, hierarchical scheduling, OMPT, ITT, hwloc, and Windows x86 feature paths. Since the header is template-heavy, errors can appear only when specific typed entrypoints instantiate the affected code.

Runtime signals should cover all typed dispatch entrypoints, ordered loops, dynamic/guided/static schedules, buffer reuse, static-steal scheduling, and hierarchical scheduling. Analytical guided tests are useful for validating `__kmp_pow` and `__kmp_dispatch_guided_remaining`.

No build or test command was run for this report; the file was inspected directly.
