# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_config_unittest.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph/node_config_unittest.ts`
- Purpose: regression tests for read-only node preview docking and port indexing.
- Important coverage: verifies single-op child docking, docking with secondary inputs, preservation of docked child port order, and basic docking without secondary inputs.
- Dependencies: `buildReadOnlyNodeConfig`, `NodeType`, graph test helpers.
- Integration role: protects preview/group-inner-graph behavior from regressions in docking logic.
- Risks: tests are narrowly focused on `next` and input direction/length; they do not cover hue/content/output filtering or multi-child ambiguity rules.
- Study notes: test comments clarify expected contract: docked children remain docked even with secondary inputs because widget routing handles those connections.
