# Research: sources/sysprof/src/libsysprof/sysprof-document-loader.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-loader.c`
Main document-loading pipeline: async memory-map from filename or fd, build `SysprofDocument`, then symbolize it with a default multi-symbolizer chain (`bundled`, `kallsyms`, `elf`, `jitmap`, optional `debuginfod`) while reporting progress and tasks. Notable details are progress being split 50/50 between parse and symbolize, task-model updates being scheduled via idle handlers, and `sysprof_document_loader_get_message()` always returning `NULL` despite a real private message string existing.
