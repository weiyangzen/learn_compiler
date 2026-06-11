# Research: sources/sysprof/src/libsysprof-capture/sysprof-version.h.in

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-version.h.in`
- Purpose: template for the generated library version header.
- Important symbols/configuration: `SYSPROF_MAJOR_VERSION`, `SYSPROF_MINOR_VERSION`, `SYSPROF_MICRO_VERSION`, `SYSPROF_VERSION`, `SYSPROF_VERSION_S`, `SYSPROF_VERSION_HEX`, and `SYSPROF_CHECK_VERSION()`.
- Dependencies/integration: consumed by `sysprof-version-macros.h` and exported via `sysprof-capture.h`; `@...@` placeholders are Meson/configure substitutions.
- Risks/study notes: purely generated metadata, but it is the root of all availability gating. If packaging generates the wrong values, compile-time API visibility becomes misleading.
