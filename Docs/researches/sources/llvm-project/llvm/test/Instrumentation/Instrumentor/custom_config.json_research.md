# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/custom_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/custom_config.json`
Purpose: custom runtime-prefix fixture. Important config changes `runtime_prefix` to `__custom_` and enables only post-load/post-store hooks. Dependencies/integration: tests namespace customization of generated runtime API names. Risks/study notes: sparse config implies unspecified options fall back to defaults.
