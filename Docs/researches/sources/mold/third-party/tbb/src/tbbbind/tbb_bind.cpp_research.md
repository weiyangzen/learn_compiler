# Research: sources/mold/third-party/tbb/src/tbbbind/tbb_bind.cpp

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbbind/tbb_bind.cpp`
Implements `tbbbind`: a hwloc-backed topology singleton plus per-arena/thread `binding_handler` objects that save, constrain, apply, and restore thread CPU affinity.

- Important symbols/configuration: `system_topology` owns parsed hwloc topology state, process affinity masks, NUMA/core-type index tables, and optional Windows processor-group masks; feature gates include `HWLOC_API_VERSION`, `__TBBBIND_HWLOC_HYBRID_CPUS_INTERFACES_PRESENT`, `__TBBBIND_HWLOC_WINDOWS_API_AVAILABLE`; exported C ABI functions are the `__TBB_internal_*` entrypoints at the bottom.
- Dependencies: hwloc API is fundamental; also uses TBB assertions/config headers. Windows-specific processor-group support depends on hwloc 2.5+ headers and `hwloc/windows.h`.
- Integration role: provides runtime topology discovery and affinity enforcement for TBB schedulers. `binding_handler` snapshots each slot’s current affinity, computes a constrained mask from NUMA/core-type/max-threads-per-core inputs, applies it on entry, and restores the prior mask on exit.
- Risks: singleton lifetime is manual (`construct`/`destroy`) and not synchronized here; parsing failure degrades to stub topology data, so callers may get valid-looking but low-fidelity results; Windows processor-group logic is subtle and version-gated; many assertions enforce invariants only in assert-enabled builds.
- Study notes: understand this file in layers: `topology_initialization`, `numa_topology_parsing`, `core_types_topology_parsing`, then `binding_handler::apply_affinity`. The exported C wrappers are thin adapters over those internals.
