# Research: sources/sysprof/src/libsysprof/tests/test-list-cpu.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-list-cpu.c`
- Minimal CLI that lists CPU info objects from a capture.
- Important API usage: `sysprof_document_list_cpu_info()`, `sysprof_cpu_info_get_id()`, `sysprof_cpu_info_get_model_name()`.
- Study note: demonstrates CPU metadata lives as a model, not just embedded strings.
