# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/multi_config_2.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/multi_config_2.json`
Purpose: second fragment in the multi-config series. Important config sets `runtime_prefix="__c2_"`, `function_regex="bar"`, and only pre-store instrumentation without IDs. Dependencies/integration: merge/selection behavior with other fragments is the likely target. Risks/study notes: minimal scope isolates store-side behavior.
