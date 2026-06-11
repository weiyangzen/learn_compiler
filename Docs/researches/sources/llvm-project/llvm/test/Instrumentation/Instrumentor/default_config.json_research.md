# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/default_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/default_config.json`
Purpose: canonical full Instrumentor schema example. Important configuration spans global toggles (`runtime_prefix`, `runtime_stubs_file`, target/function regexes, demangling, host/GPU enablement) plus module/global/function/instruction pre/post hook schemas with `enabled`, `filter`, field-selection flags, and `.replace` capabilities. Dependencies/integration: this is the richest visible specification for what the Instrumentor can emit. Risks/study notes: treat it as the reference contract; the presence of both descriptive keys and boolean field selectors suggests config-driven API/stub generation.
