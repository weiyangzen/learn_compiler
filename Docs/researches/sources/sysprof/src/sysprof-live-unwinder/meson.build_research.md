# Research: sources/sysprof/src/sysprof-live-unwinder/meson.build

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-live-unwinder/meson.build`
- Purpose: build/install definition for `sysprof-live-unwinder` and its tests.
- Important configuration: links `libsysprof_static_dep` plus `libdw`; installs executable into `pkglibexecdir`; enters `tests` subdir.
- Integration role: packages the unwinder as an internal helper binary rather than a standard user-facing executable path.
- Risks: hard dependency on `libdw` means this component is Linux/elfutils-oriented.
- Study notes: source set is small and clearly separated from GUI/CLI code.
