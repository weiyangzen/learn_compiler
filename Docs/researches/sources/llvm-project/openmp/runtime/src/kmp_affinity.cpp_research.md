# Research: sources/llvm-project/openmp/runtime/src/kmp_affinity.cpp

## Purpose

`kmp_affinity.cpp` implements the OpenMP runtime's affinity and topology machinery. It discovers the machine topology, normalizes it into `kmp_topology_t`, creates OS-processor masks for OpenMP places and Intel affinity modes, applies `KMP_HW_SUBSET`, binds worker threads, records per-thread topology metadata, and restores/cleans affinity state at shutdown.

The file is the operational companion to `kmp_affinity.h`: the header declares the mask/topology abstractions, while this file fills in discovery algorithms, parsers, binding entry points, and diagnostics.

## Important APIs/Data Structures

- Global topology state: `__kmp_topology`, `__kmp_hw_subset`, `__kmp_affin_fullMask`, and `__kmp_affin_origMask` are the central shared objects used by initialization, binding, and API calls.
- `machine_hierarchy` and `__kmp_get_hierarchy()` provide cached hierarchy data for hierarchical barriers, derived from detected topology ratios when available.
- Hardware naming helpers `__kmp_hw_get_catalog_string()`, `__kmp_hw_get_keyword()`, and `__kmp_hw_get_core_type_string()` translate `kmp_hw_t` and hybrid-core enum values into diagnostics and environment-facing names.
- `kmp_hw_thread_t` methods sort hardware-thread records either by physical IDs (`compare_ids`) or affinity compact ordering (`compare_compact`).
- `kmp_topology_t` methods allocate, sort, canonicalize, print, restrict, and filter topology data. Canonicalization removes uninformative radix-1 layers, computes ratios/counts, sets `sub_ids`, globals such as `nPackages`, and last-level cache equivalence.
- `KMPAffinity::pick_api()` selects the affinity backend implementation: hwloc when requested and available, otherwise native platform APIs.
- Topology discovery functions build `__kmp_topology`: `__kmp_affinity_create_hwloc_map()`, `__kmp_affinity_create_x2apicid_map()`, `__kmp_affinity_create_apicid_map()`, `__kmp_affinity_create_cpuinfo_map()`, `__kmp_affinity_create_proc_group_map()`, and `__kmp_affinity_create_flat_map()`.
- Place and proclist builders include `__kmp_create_os_id_masks()`, `__kmp_affinity_process_proclist()`, and `__kmp_affinity_process_placelist()`.
- Public/runtime-facing binding and affinity helpers include `__kmp_affinity_initialize()`, `__kmp_affinity_uninitialize()`, `__kmp_affinity_set_init_mask()`, `__kmp_affinity_bind_init_mask()`, `__kmp_affinity_bind_place()`, `__kmp_aux_set_affinity()`, `__kmp_aux_get_affinity()`, and mask-proc accessors.

## Control Flow

Initialization begins by ensuring full/original masks in `__kmp_aux_affinity_initialize_masks()`. If affinity is capable, it reads the current system affinity mask, optionally respects it, or expands to the entire machine mask while excluding offline Linux CPUs. On Windows it may also set process affinity to match the expanded full mask.

`__kmp_aux_affinity_initialize_topology()` then chooses a topology discovery path. In automatic mode it tries hwloc, x2APIC, legacy APIC, `/proc/cpuinfo` or AIX SRAD, Windows processor groups, then flat topology. A user-requested topology method is fatal on failure, except the flat/group paths that should not fail. When a map succeeds, the topology is canonicalized, optionally printed, and then filtered by `KMP_HW_SUBSET`.

After topology discovery, `__kmp_aux_affinity_initialize()` sets requested granularity, builds `affinity.os_id_masks`, parses explicit places or proclists when needed, or sorts topology into logical, physical, compact, scatter, or balanced mask order. It stores per-place topology IDs/attributes via `__kmp_affinity_get_topology_info()` and marks the affinity settings initialized.

At thread setup time, `__kmp_affinity_set_init_mask()` chooses the mask/place for a GTID, accounting for hidden helper threads and `OMP_PROC_BIND` state. `__kmp_affinity_bind_init_mask()` applies that initial mask with `__kmp_set_system_affinity()`. Later place movement uses `__kmp_affinity_bind_place()`.

The balanced affinity path uses `__kmp_balanced_affinity()` at runtime. Uniform topologies are mapped arithmetically from thread ID to core/thread positions. Non-uniform topologies use `procarr` and helper functions to distribute threads over available cores and processors.

Shutdown runs through `__kmp_affinity_uninitialize()`, freeing mask arrays, parsed proclists, topology IDs/attributes, full/original masks, `procarr`, OS-ID maps, hwloc topology, `KMP_HW_SUBSET`, `__kmp_topology`, and the selected affinity backend.

## Dependencies

- Internal runtime headers: `kmp.h`, `kmp_affinity.h`, `kmp_i18n.h`, `kmp_io.h`, `kmp_str.h`, `kmp_wrapper_getpid.h`, and optionally `kmp_dispatch_hier.h`.
- Platform affinity backends are provided by the classes declared in `kmp_affinity.h`, especially `__kmp_affinity_dispatch`, `KMP_CPU_*` mask macros, and `KMP_AFFINITY_CAPABLE()`.
- hwloc integration is conditional on `KMP_HWLOC_ENABLED` and uses hwloc topology objects, PU/core/package/cache/group types, CPU kinds, and bitmap APIs.
- x86/x86_64 CPUID discovery depends on `__kmp_x86_cpuid()` and CPUID leaves 1, 4, 0xb, 0x1f, and 0x1a for APIC/cache/hybrid information.
- Linux and AIX topology discovery depend on `/sys/devices/system/cpu`, `/proc/cpuinfo` or `KMP_CPUINFO_FILE`, AIX resource-set APIs, and `syssmt()`.
- Diagnostics and fatal behavior go through `KMP_INFORM`, `KMP_WARNING`, `KMP_FATAL`, `__kmp_msg`, and i18n message IDs.

## Integration Points

- Environment configuration flows from `__kmp_affinity`, `__kmp_hh_affinity`, `__kmp_affinity_top_method`, `__kmp_affinity_num_places`, `__kmp_nested_proc_bind`, `KMP_HW_SUBSET`, `OMP_PLACES`, and `OMP_PROC_BIND`.
- The OpenMP thread object `kmp_info_t` receives `th_affin_mask`, `th_current_place`, place partition fields, `th_topology_ids`, and `th_topology_attrs`.
- Hierarchical scheduling/barriers consume `machine_hierarchy`, `__kmp_hier_max_units`, and `__kmp_hier_threads_per`.
- Hidden helper threads use a separate affinity object and avoid normal `OMP_PLACES`/`OMP_PROC_BIND` place binding.
- External affinity APIs are implemented through the `__kmp_aux_*` functions and, on Unix-like platforms, `kmp_set_thread_affinity_mask_initial()`.
- Weighted iteration support can use `__kmp_get_first_osid_with_ecore()` to find the first Atom/E-core OS processor.

## Risks

- Topology discovery is heavily conditional. Changes can accidentally break one OS/architecture path while succeeding on common Linux x86 builds.
- CPUID topology decoding assumes valid, unique APIC/x2APIC IDs and consistent CPUID fields across packages; invalid firmware/virtualization data falls back or becomes fatal when explicitly requested.
- `KMP_HW_SUBSET` filtering mutates `__kmp_affin_fullMask`, `__kmp_avail_proc`, and topology counts. Errors can silently change the runtime's notion of available processors.
- The explicit place/proclist parsers rely on earlier syntax validation and assertions; invalid runtime strings in non-assert builds must still be handled by warnings and empty-mask fallbacks.
- Global static state (`newMasks`, `procarr`, `__kmp_osid_to_hwthread_map`, topology globals) makes initialization/uninitialization order important, especially for repeated runtime teardown in a static library scenario.
- Windows processor groups, AIX single-CPU binding semantics, Linux offline CPUs, and hybrid core attributes each have special cases that are easy to regress with generic affinity changes.

## Test/Build Signals

- Compile coverage should include at least one `KMP_AFFINITY_SUPPORTED` build and ideally matrix entries for `KMP_HWLOC_ENABLED`, x86/x2APIC, Linux `/proc/cpuinfo`, Windows processor groups, and AIX/native paths where available.
- Runtime smoke tests should exercise `KMP_AFFINITY=none`, `verbose`, `compact`, `scatter`, `balanced`, `logical`, `physical`, and explicit proclists.
- OpenMP 4+ place tests should cover `OMP_PLACES` explicit lists, negated places, range/count/stride forms, `OMP_PROC_BIND`, and place partition updates.
- Hardware-subset tests should cover relative and absolute `KMP_HW_SUBSET`, invalid over-large requests, all-filtered requests, cache/module/die layers, and hybrid core type/efficiency selectors.
- Build diagnostics are meaningful: failed requested topology methods call `KMP_FATAL`, while automatic discovery failures should fall through to later methods and eventually the flat map.
- Memory cleanup can be validated by repeated initialize/uninitialize cycles and sanitizer runs around mask arrays, hwloc topology lifetime, `procarr`, and `__kmp_osid_to_hwthread_map`.
