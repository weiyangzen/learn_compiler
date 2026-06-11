# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/load_store_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/load_store_config.json`
Purpose: focused load/store instrumentation config with rich argument capture and replacement. Important fields enable `pointer`, `pointer_as`, `value`/`value.replace`, `value_size`, `alignment`, `value_type_id`, atomic metadata, and explicitly disable `base_pointer_info`; there are no IDs here. Dependencies/integration: likely used to test generated hook signatures for memory operations specifically. Risks/study notes: good study sample for the difference between pre-hook pointer replacement and post-hook value replacement.
