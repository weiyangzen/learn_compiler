# Research: sources/perfetto/protos/perfetto/config/profiling/java_hprof_config.proto

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/profiling/java_hprof_config.proto`
Purpose: configures managed-heap graph dumps for `android.java_hprof`.

Important symbols/configuration:
- `ContinuousDumpConfig` controls periodic dump timing and whether candidate PID scanning happens only once or before every dump.
- Target selection mirrors heapprofd in simplified form: `process_cmdline`, `pid`, `target_installed_by`, `min_anonymous_memory_kb`.
- `dump_smaps` augments heap dumps with filtered memory-map data.
- `ignored_types` excludes noisy object classes from the resulting profile.

Dependencies/integration role:
- Embedded in `DataSourceConfig.java_hprof_config`.
- Depends on Android runtime behavior for cmdline matching and installed-package filtering; comments explicitly describe Android S vs T+ matching semantics.
- Conceptually adjacent to heapprofd, but focused on managed heap snapshots rather than allocation sampling.

Risks:
- Matching semantics are version-dependent and nontrivial; the same `process_cmdline` value can behave differently across Android releases.
- `dump_smaps` can increase overhead and only includes a constrained subset of mappings.
- As with other `proto2` configs, unset fields rely on producer defaults, which may vary by platform version.

Study notes:
- Compared with `HeapprofdConfig`, this schema is much smaller and more dump-oriented.
- The most important detail for readers is the change in wildcard matching semantics on Android T+, because it directly affects target selection fidelity.
