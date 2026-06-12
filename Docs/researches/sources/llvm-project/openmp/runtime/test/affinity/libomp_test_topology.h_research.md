# Research: sources/llvm-project/openmp/runtime/test/affinity/libomp_test_topology.h

## Purpose
This header provides Linux topology-discovery and OpenMP place-partition validation helpers for libomp affinity tests.

## Important APIs/data structures
It defines `topology_obj_type_t` for thread, core, and socket objects, and `place_list_t` containing place count, current place, place numbers, and affinity masks. Important helpers include file parsers, `topology_get_mask_from_file`, `topology_get_num_cpus`, `topology_using_full_mask`, `topology_alloc_type_places`, `topology_alloc_openmp_places`, `topology_alloc_openmp_partition`, `topology_free_places`, `topology_print_places`, `proc_bind_die`, and `proc_bind_check`.

## Control flow
Topology allocation scans `/sys/devices/system/cpu/cpuN`, reads `thread_siblings_list` for cores or `core_siblings_list` for sockets, deduplicates masks for non-thread objects, and returns a place list. OpenMP place allocation queries `omp_get_num_places`, `omp_get_place_num_procs`, and `omp_get_place_proc_ids`. Partition allocation queries `omp_get_partition_num_places` and `omp_get_partition_place_nums`. `proc_bind_check` normalizes child partitions, then validates spread, close, or master/primary placement rules based on team size and parent place count.

## Dependencies
It depends on `libomp_test_affinity.h`, Linux `/sys` CPU topology files, directory APIs, `omp.h`, `stdarg.h`, and OpenMP place/partition APIs.

## Integration points
This header underpins tests for `OMP_PLACES`, `KMP_AFFINITY`, `KMP_HW_SUBSET`, and `proc_bind` behavior by translating both OS topology and runtime OpenMP state into comparable `place_list_t` structures.

## Risks
The code assumes Linux sysfs topology layout and skips portability. Some allocation helpers allocate temporary `ids` arrays without freeing them. `proc_bind_check` contains detailed wraparound partition logic that is easy to regress and has diagnostics that terminate the process immediately.

## Test/build signals
Signals are successful Linux affinity test compilation and runtime validation across topology, place, hardware-subset, and proc-bind tests. Constrained CPU masks or missing sysfs files can cause skips or failures.
