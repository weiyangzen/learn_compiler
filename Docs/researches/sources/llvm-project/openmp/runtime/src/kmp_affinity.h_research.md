# Research: sources/llvm-project/openmp/runtime/src/kmp_affinity.h

## Purpose

`kmp_affinity.h` declares the OpenMP runtime's affinity backend implementations and the in-memory topology model used by `kmp_affinity.cpp`. It provides platform-specific `KMPAffinity` subclasses for hwloc, native Unix-like systems, and Windows; compact hardware-thread/topology data structures; `KMP_HW_SUBSET` storage; and hierarchy metadata used by barrier scheduling.

The header is both an abstraction boundary and a platform dispatch layer. Code outside this file can operate on `KMPAffinity::Mask` and `kmp_topology_t` without directly knowing whether the mask is backed by hwloc bitmaps, native bit arrays, Windows processor groups, or AIX binding behavior.

## Important APIs/Data Structures

- `KMPHwlocAffinity` is compiled under `KMP_AFFINITY_SUPPORTED && KMP_HWLOC_ENABLED`. Its nested `Mask` wraps `hwloc_cpuset_t` and implements bit operations, iteration, thread affinity get/set, optional Windows process affinity, and processor-group detection.
- `KMPNativeAffinity` has separate platform implementations. Unix-like/AIX builds store a dynamically allocated `unsigned long` bitset sized by `__kmp_affin_mask_size`; Windows builds use `GROUP_AFFINITY`/processor-group APIs when necessary.
- Native Linux syscall constants for `sched_setaffinity` and `sched_getaffinity` are defined and compile-checked for supported architectures when missing from system headers.
- `kmp_hw_attr_t` stores optional hybrid-core metadata: core type and core efficiency. It has containment/equality helpers and is size-checked against the public/internal affinity attribute structure when affinity is enabled.
- `kmp_hw_thread_t` represents one hardware thread with topology IDs, dense sub-IDs, a leader bit for place grouping, OS processor ID, original discovery index, and optional hybrid attributes.
- `kmp_topology_t` owns a compact topology model: ordered layer types, ratios, counts, equivalent type mapping, uniformity flag, hardware-thread array, and hybrid-core summaries.
- `kmp_hw_subset_t` stores parsed `KMP_HW_SUBSET` items, including per-layer counts, offsets, attributes, an absolute/relative mode flag, and canonicalization helpers.
- `hierarchy_info` stores barrier hierarchy fanout arrays (`numPerLevel`, `skipPerLevel`) and supports thread-safe initialization/resizing.

## Control Flow

Mask control flow starts with `KMPAffinity::pick_api()` in the implementation, which instantiates one of the backend classes declared here. The selected class allocates masks, creates mask arrays, indexes mask arrays, binds one thread to one OS processor, and reports its API type.

For hwloc, `determine_capable()` initializes/loads the hwloc topology and enables affinity only if hwloc supports current-thread bind/get operations and PU discovery. `KMPHwlocAffinity::Mask` delegates all set/clear/copy/boolean/iteration operations to hwloc bitmap functions and binds through `hwloc_get_cpubind()`/`hwloc_set_cpubind()`.

For native Unix-like platforms, `KMPNativeAffinity::Mask` manages bit arithmetic directly over the runtime-sized mask. Linux calls `sched_getaffinity`/`sched_setaffinity` by syscall number, BSD-like systems use `pthread_getaffinity_np()`/`pthread_setaffinity_np()`, and AIX maps get-affinity to the available CPU set while set-affinity iterates candidate CPUs and calls `bindprocessor()`.

`kmp_topology_t` is allocated as one contiguous block containing the topology object, hardware-thread table, and arrays for types/ratios/counts. Discovery code fills `kmp_hw_thread_t` entries, calls `sort_ids()`, then `canonicalize()`. After canonicalization, clients use `set_granularity()`, `is_close()`, `restrict_to_mask()`, `filter_hw_subset()`, ratio/count queries, and compact sorting.

`kmp_hw_subset_t` grows its item array as parsed entries are pushed. When relative subsets are canonicalized, it injects missing socket/core/thread layers and marks the subset absolute so filtering can target the traditional layer set consistently.

`hierarchy_info::init()` derives hierarchy levels from `__kmp_topology` when available or builds a fallback tree from the thread count. `resize()` extends hierarchy capacity for oversubscription or larger teams.

## Dependencies

- Includes `kmp.h` and `kmp_os.h` for runtime globals, platform macros, affinity base classes, mask allocation macros, assertion/fatal helpers, OS conditionals, and hardware type enums.
- hwloc code depends on `__kmp_hwloc_topology`, `__kmp_hwloc_error`, hwloc bitmap APIs, hwloc CPU binding APIs, and topology support flags.
- Native Linux code depends on architecture macros and syscall numbers for `sched_setaffinity`/`sched_getaffinity`.
- BSD/NetBSD/DragonFly paths depend on pthread affinity APIs and `cpuset_t` compatibility.
- AIX paths depend on `bindprocessor()`, `thread_self()`, resource-set headers, dynamic reconfiguration headers, and `syssmt()`.
- Windows paths depend on processor groups, process/thread affinity APIs, `DWORD_PTR` sizing, and runtime globals such as `__kmp_num_proc_groups`.

## Integration Points

- `KMPAffinity::Mask` subclasses implement the common mask operations consumed by `KMP_CPU_*` macros, `__kmp_get_system_affinity()`, `__kmp_set_system_affinity()`, topology filtering, and place construction.
- `KMPAffinity::get_api_type()` lets implementation code distinguish hwloc from native dispatch when choosing topology discovery behavior.
- `kmp_topology_t` is exposed through `extern kmp_topology_t *__kmp_topology` and is consumed by affinity initialization, balanced affinity, hierarchical scheduling, topology diagnostics, and thread metadata assignment.
- `kmp_hw_subset_t` is exposed through `extern kmp_hw_subset_t *__kmp_hw_subset` and is filled by environment parsing before `kmp_topology_t::filter_hw_subset()`.
- `hierarchy_info` relies on `__kmp_topology` but feeds barrier state through `__kmp_get_hierarchy()` in the implementation.
- Hybrid attribute compatibility is maintained by `KMP_BUILD_ASSERT(sizeof(kmp_hw_attr_t) == sizeof(kmp_affinity_attrs_t))`, so internal topology attributes can be copied into thread affinity metadata.

## Risks

- The header contains substantial inline platform code. A build guard or include change can affect ABI and compilation across many OS/architecture combinations.
- The native mask class assumes `__kmp_affin_mask_size` is correctly initialized before masks are allocated and that bit indices are within the allocated range.
- Linux syscall-number definitions intentionally hard-code architecture values; a new architecture must be added explicitly or compilation stops with `#error Unknown or unsupported architecture`.
- `kmp_topology_t::allocate()` performs manual contiguous allocation and type punning. Field layout changes must preserve alignment and the expected array capacities.
- `kmp_hw_subset_t::canonicalize()` compares `top->get_level(type)` with `KMP_HW_UNKNOWN`, while `get_level()` returns `-1` for absence. This currently works because `KMP_HW_UNKNOWN` is also represented as an enum value, so changes to enum values or sentinel conventions would be risky.
- `hierarchy_info` uses low-level atomic flags and busy waits for init/resize coordination; missed state transitions can deadlock runtime barrier setup.

## Test/Build Signals

- Header changes need compile checks across affinity-enabled and affinity-disabled configurations because most declarations are under `KMP_AFFINITY_SUPPORTED`.
- Platform matrix builds should cover hwloc, Linux native, BSD-like native, AIX, and Windows processor-group variants when possible.
- Unit or runtime tests should validate mask operations: set, clear, zero, empty, copy, and/or/not, equality, begin/end/next, and system get/set error propagation.
- Topology model tests should exercise allocation/deallocation, ID sorting, compact sorting, layer insertion, canonicalization, equivalence mapping, ratio/count queries, and `KMP_HW_SUBSET` canonicalization.
- Hybrid-core tests should validate `kmp_hw_attr_t` containment and copying into `kmp_affinity_attrs_t`.
- Concurrency tests around hierarchical barriers should cover first initialization, simultaneous initialization, and resize after teams exceed the original hardware-thread count.
