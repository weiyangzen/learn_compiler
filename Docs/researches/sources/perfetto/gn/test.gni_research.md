# Research: sources/perfetto/gn/test.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/test.gni`
- Defines a portable `test` template and `perfetto_unittest_source_set` depending on whether Perfetto is standalone, in Chromium, or embedded. Standalone makes tests real executables; embedder mode can collapse them to inert groups.
- Integration prevents unit tests from being auto-built in some embedder configurations. Risk is behavioral divergence across build environments: the same target name may be executable, delegated to Chromium, or a no-op group.
