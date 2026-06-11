# Research: sources/perfetto/src/trace_processor/metrics/sql/android/cpu_info.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/cpu_info.sql`
Loads `power_profile_data.sql`, maps cluster IDs to core-type labels, filters `power_profile` by build fingerprint, and derives `core_cluster_per_cpu`, `core_type_per_cpu`, and `cpu_cluster_power`. Important symbols are `cluster_core_type`, `device_power_profile`, and the three derived views; dependency is the static `power_profile` table plus `metadata`. Integration role is shared CPU-topology/power metadata for startup, codec, and other CPU-aware metrics; risks/study notes: matching is substring-based on build fingerprint, and core-type mapping is hard-coded to three cluster labels.
