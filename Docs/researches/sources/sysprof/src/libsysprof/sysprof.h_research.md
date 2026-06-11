# Research: sources/sysprof/src/libsysprof/sysprof.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof.h`
- Umbrella public header for the library, re-exporting the full public API under `SYSPROF_INSIDE`.
- Integration role: main include for applications/tests; collects instruments, document types, symbolizers, capture-analysis helpers, and utility types.
- Study note: header composition also reflects the public ABI surface for the `libsysprof` build.
