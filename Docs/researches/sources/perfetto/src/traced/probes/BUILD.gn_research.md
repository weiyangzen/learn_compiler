# Research: sources/perfetto/src/traced/probes/BUILD.gn

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/BUILD.gn`
- Purpose: top-level build graph for `traced_probes`, its reusable implementation layers, and probe unittests.
- Important targets: `executable("traced_probes")`, `source_set("probes")`, `source_set("probes_src")`, `source_set("data_source")`, and `perfetto_unittest_source_set("unittests")`; this file wires in all individual probe modules such as `android_aflags`, `android_log`, `android_kernel_wakelocks`, etc.
- Study notes: layering avoids cycles (`data_source` split out), and `assert_no_deps` guards against unwanted protobuf-lite/abseil linkage in some build modes.
