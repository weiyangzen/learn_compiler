# Research: sources/lttng-tools/include/lttng/lttng-export.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/lttng-export.h`
Minimal symbol-visibility abstraction. `LTTNG_EXPORT` is empty on Windows/Cygwin and `__attribute__((visibility("default")))` elsewhere, making it part of the public ABI boundary for all exported headers. Integration role is straightforward but pervasive. Risk is mostly platform behavior: Windows DLL export/import handling is intentionally not specialized here.
