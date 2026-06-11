# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-writer.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-writer.h`
- Purpose: public writer API for constructing capture files programmatically.
- Important symbols/configuration: constructors (`new`, `new_from_fd`, `new_from_env`), lifecycle/stat APIs, all frame emission APIs, counter APIs, persistence APIs (`flush`, `save_as`, `splice`, `create_reader`), and internal-only helpers marked `SYSPROF_INTERNAL`.
- Dependencies/integration: includes `sysprof-capture-types.h` and version macros; this is the public surface consumed by profilers, tooling, and the `writer-cat` implementation.
- Risks/study notes: the header intentionally mixes stable public API and hidden internal entry points; consumers outside the library should ignore `_sysprof_*`. Version annotations matter because newer frame types (`allocation`, `overlay`) are not always available.
