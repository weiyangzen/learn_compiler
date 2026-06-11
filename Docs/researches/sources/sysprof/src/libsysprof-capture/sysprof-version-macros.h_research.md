# Research: sources/sysprof/src/libsysprof-capture/sysprof-version-macros.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-version-macros.h`
- Purpose: compile-time availability/deprecation policy layer generated around the library version.
- Important symbols/configuration: `SYSPROF_VERSION_*` constants, `SYSPROF_VERSION_MIN_REQUIRED`, `SYSPROF_VERSION_MAX_ALLOWED`, `SYSPROF_AVAILABLE_IN_*`, `SYSPROF_DEPRECATED_IN_*`, and `_SYSPROF_UNAVAILABLE`.
- Dependencies/integration: every public header uses these annotations to expose or warn on APIs by version band.
- Risks/study notes: comments still refer to “Builder” and `ide.h`, showing this was adapted from another project and may confuse maintainers. Correct behavior depends on generated `sysprof-version.h` values being consistent with the build.
