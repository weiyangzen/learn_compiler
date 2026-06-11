# Research: sources/perfetto/protos/perfetto/config/profiling/heapprofd_config.proto

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/profiling/heapprofd_config.proto`
Purpose: configures native heap profiling for `android.heapprofd`, including target selection, sampling policy, dump behavior, and safety/overload controls.

Important symbols/configuration:
- Target selection: `process_cmdline`, `pid`, `target_installed_by`, `all`, `no_startup`, `no_running`.
- Heap selection: `heaps`, `exclude_heaps`, `all_heaps`, `heap_sampling_intervals`, with `sampling_interval_bytes` as the fallback/default rate.
- Resource controls: `adaptive_sampling_shmem_threshold`, `adaptive_sampling_max_sampling_interval_bytes`, `shmem_size_bytes`, `block_client`, `block_client_timeout_us`, `max_heapprofd_memory_kb`, `max_heapprofd_cpu_secs`.
- Output shaping: `stream_allocations`, `skip_symbol_prefix`, `continuous_dump_config`, `dump_at_max`.
- Escape-hatch flags: `disable_fork_teardown`, `disable_vfork_detection`.
- `reserved 12` preserves a removed field.

Dependencies/integration role:
- Embedded in `DataSourceConfig.heapprofd_config`.
- Strongly coupled to Android platform behavior and heapprofd producer/runtime implementation.
- Comments encode compatibility constraints by Android version and process eligibility rules.

Risks:
- This is a high-risk config surface: bad sampling intervals, `all = true`, or blocking behavior can overload the system or crash processes on some builds.
- Several fields have cross-field invariants the schema cannot enforce, such as non-zero sampling intervals and matching lengths for `heaps`/`heap_sampling_intervals`.
- `no_startup` and `no_running` are mutually exclusive by comment, but not by wire schema.
- Normalization rules for `process_cmdline` are easy to misunderstand and materially affect matching.

Study notes:
- The proto is doing two jobs: selecting what to profile and protecting the system from profiler overhead.
- Read comments as part of the spec; many essential constraints are documentary rather than encoded.
