# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/rt_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/rt_config.json`
Purpose: runtime-stub generation config. Important configuration is `runtime_stubs_file="rt.c"` under the default instrumentor prefix, plus rich pre/post load/store schemas including replaceable pointer/value fields and IDs. Dependencies/integration: intended to test emitting a companion runtime source file, not just IR instrumentation decisions. Risks/study notes: compare with `bad_rt_config.json` for expected-valid vs invalid stub output settings.
