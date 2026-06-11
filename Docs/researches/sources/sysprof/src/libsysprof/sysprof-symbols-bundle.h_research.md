# Research: sources/sysprof/src/libsysprof/sysprof-symbols-bundle.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbols-bundle.h`
- Public instrument header for the symbol-bundling feature with constructor plus `enable-debuginfod` getter/setter.
- ABI notes: constructor is available in all versions, but debuginfod controls are marked `SYSPROF_AVAILABLE_IN_48`.
- Study note: the public type is opaque; actual bundling work is entirely in the instrument lifecycle.
