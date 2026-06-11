# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/multi_config_3.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/multi_config_3.json`
Purpose: third multi-config fragment. Important config sets `runtime_prefix="__c3_"`, `function_regex="baz"`, and only post-load instrumentation with IDs. Dependencies/integration: complements configs 1/2/4 for combined behavior tests. Risks/study notes: this isolates post-event load emission.
