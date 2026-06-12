# Research: sources/llvm-project/openmp/runtime/src/kmp_lock.h

## Purpose

`kmp_lock.h` defines the OpenMP runtime's lock data layouts, lock-kind selection model, lock initialization constants, and the public/internal function declarations used by lock implementations elsewhere in the runtime. It bridges several ABI constraints: compiler-provided storage for `omp_lock_t` and `omp_nest_lock_t`, internal runtime locks used during startup and normal operation, user-visible OpenMP locks, and dynamic dispatch for hinted or platform-specific lock implementations.

The header is deliberately self-contained enough to avoid including `kmp.h`, copying a small set of definitions such as `KMP_PAD`, `KMP_GTID_DNE`, and the forward declaration of `ident_t` to avoid circular dependencies.

## Important APIs and Data Structures

- Lock storage sizing macros: `OMP_LOCK_T_SIZE`, `OMP_NEST_LOCK_T_SIZE`, `OMP_CRITICAL_SIZE`, and `INTEL_CRITICAL_SIZE` encode ABI expectations for compiler-allocated lock and critical-section storage.
- Common lock bookkeeping: `kmp_lock_flags_t`, `kmp_lock_index_t`, `kmp_lock_pool_t`, and `__kmp_validate_locks()` support lock metadata, lock table indexes, and free-list reuse.
- Test-and-set locks: `kmp_base_tas_lock_t` stores an atomic `poll` owner/free field and `depth_locked`; `kmp_tas_lock_t` wraps it in a union with pool and alignment members. APIs include acquire, test, release, init, destroy, and nested variants.
- Futex locks: enabled by `KMP_USE_FUTEX` on Linux x86, x86_64, ARM, and AArch64. `kmp_base_futex_lock_t` uses a volatile `poll` and nested depth field with the same operation family as TAS locks.
- Ticket locks: `kmp_base_ticket_lock_t` contains `initialized`, `self`, source `location`, `next_ticket`, `now_serving`, `owner_id`, `depth_locked`, and `flags`. `kmp_ticket_lock_t` is cache-line padded and has static initializer support.
- Queuing locks: `kmp_base_queuing_lock_t` includes initialized pointer, location, 8-byte-aligned `tail_id`/`head_id`, ticket fields, owner, nesting depth, and flags. A build assertion enforces the `tail_id` alignment required for 8-byte compare-and-swap.
- Adaptive locks: when `KMP_USE_ADAPTIVE_LOCKS` is enabled, `kmp_adaptive_lock_info_t` and `kmp_adaptive_lock_t` add speculative/adaptive statistics and thresholds on top of queuing locks.
- DRDPA locks: `kmp_base_drdpa_lock_t` implements dynamically reconfigurable distributed polling areas with cache-line separated poll arrays, masks, ticket fields, owner/depth state, and cleanup metadata.
- Runtime-purpose aliases: `kmp_bootstrap_lock_t` and `kmp_lock_t` both map to ticket locks, with inline wrappers using either `KMP_GTID_DNE` or a caller-provided global thread id.
- User-lock union: `kmp_user_lock_t` can hold TAS, futex, ticket, queuing, DRDPA, optional adaptive, or pool storage. `kmp_lock_kind_t` enumerates configured user lock kinds.
- Non-dynamic user lock dispatch: function-pointer variables such as `__kmp_acquire_user_lock_with_checks_`, `__kmp_release_user_lock_with_checks_`, and metadata accessors are bound through `__kmp_set_user_lock_vptrs()`.
- Dynamic lock dispatch: when `KMP_USE_DYNAMIC_LOCK` is enabled, `kmp_dyna_lock_t`, `kmp_dyna_lockseq_t`, direct/indirect lock tags, `kmp_indirect_lock_t`, dispatch tables, and `kmp_indirect_lock_table_t` support lock type extraction and jump-table calls.
- Spin backoff: `kmp_backoff_t`, `__kmp_spin_backoff_params`, and `__kmp_spin_backoff()` define shared state for lock spinning/backoff behavior.

## Control Flow

The header's control flow is compile-time and wrapper-driven rather than algorithmic implementation. It first selects ABI sizes and available lock families from OS, architecture, and build macros. It then declares concrete lock layouts and operation functions for each implementation, followed by higher-level aliases for bootstrap and internal runtime locks.

For non-dynamic user locks, calls flow through function-pointer variables selected by `__kmp_set_user_lock_vptrs()`. Some Linux TAS paths are inlined for simple and nested user locks, performing consistency checks, atomic compare-store acquisition, spin/yield loops, and FSync instrumentation before falling back to the function table for other lock kinds.

For dynamic user locks, calls are organized around tags encoded in user lock storage. Direct locks store type information in low bits of the lock word, while indirect locks store a pointer or table index to `kmp_indirect_lock_t`. Macros extract tags or indexes, then dispatch to direct or indirect operation tables. Indirect allocation and lookup are chunked through `__kmp_i_lock_table` and `__kmp_get_i_lock()`.

## Dependencies

This header includes `limits.h`, `stddef.h`, `kmp_debug.h`, and `kmp_os.h`; in C++ mode it also includes `<atomic>` and exposes declarations inside `extern "C"`. Several paths depend on macros and APIs supplied by other OpenMP runtime headers, including `CACHE_LINE`, `KMP_ALIGN_CACHE`, `KMP_BUILD_ASSERT`, `KMP_OS_*`, `KMP_ARCH_*`, `KMP_USE_DYNAMIC_LOCK`, `KMP_USE_TSX`, `KMP_USE_ADAPTIVE_LOCKS`, atomic helpers, yield/backoff macros, and FSync instrumentation. Linux TAS consistency-check paths include `kmp_i18n.h` for `KMP_FATAL` and reference `__kmp_env_consistency_check`.

The declared functions are implemented outside this header, primarily in runtime lock implementation sources. The file assumes `std::atomic` is available in C++ builds and uses MSVC-specific alternate atomic typedef spellings in ticket-lock layout.

## Integration Points

`kmp_lock.h` is the central lock ABI contract between OpenMP API entry points, internal runtime synchronization, debugger/tool metadata, and platform atomic primitives. OpenMP APIs such as `omp_init_lock`, `omp_set_lock`, `omp_test_lock`, nested-lock variants, and critical-section handling eventually depend on these layouts and dispatch tables.

The file integrates with compiler ABI choices for user lock object size, especially GCC compatibility on Linux/AIX where regular locks may occupy only an `int`. It also integrates with runtime startup through bootstrap locks, with internal synchronization through `kmp_lock_t`, with consistency/error reporting via `KMP_FATAL`, and with tooling metadata through `ident_t`, lock locations, lock flags, and critical-section markers.

Dynamic locks integrate hinted locks and TSX-capable variants without changing the external `omp_lock_t` storage contract. The indirect lock table is an integration point for platforms where compiler lock storage cannot hold a pointer.

## Risks

ABI layout is the largest risk. Lock structs are overlaid with compiler-allocated OpenMP lock objects, free-list pool nodes, and table indexes; changing field order, alignment, padding, or static initializers can break existing binaries or cross-compiler compatibility. Big-endian 64-bit TAS field ordering and queuing-lock `tail_id` alignment are especially sensitive.

Memory ordering is another high-risk area. The header mixes `std::atomic`, volatile fields, platform atomics from `kmp_os.h`, explicit fences, and lock-specific invariants. A seemingly local change to a field type or wrapper macro can weaken acquire/release semantics or cause data races.

Dynamic-lock tag encoding depends on low bits and object sizes. Incorrect assumptions about `OMP_LOCK_T_SIZE`, pointer size, or tag extraction can dispatch to the wrong operation table or corrupt indirect lock indexes. Consistency-check macros also rely on simple-vs-nestable depth conventions such as `depth_locked == -1`.

Conditional compilation increases test risk: futex, TSX, adaptive locks, Linux TAS inline fast paths, MSVC ticket layout, and non-dynamic locks expose different APIs and layouts. A platform that compiles a rarely used branch may reveal missing declarations or incompatible casts.

## Test/Build Signals

Useful build signals include compiling the OpenMP runtime under multiple OS/architecture configurations, especially Linux x86_64, Linux AArch64, Windows/MSVC, big-endian 64-bit, and configurations with and without `KMP_USE_FUTEX`, `KMP_USE_DYNAMIC_LOCK`, `KMP_USE_TSX`, and `KMP_USE_ADAPTIVE_LOCKS`.

Runtime test signals should include OpenMP simple locks, nested locks, critical sections, lock misuse diagnostics when consistency checking is enabled, high-contention stress tests, nested-depth behavior, lock cleanup, and startup/shutdown paths that exercise bootstrap locks. ABI-sensitive checks should verify `sizeof`, alignment, static initialization, lock table use when compiler storage is smaller than a pointer, and debugger/tool-visible lock metadata such as locations and flags.
