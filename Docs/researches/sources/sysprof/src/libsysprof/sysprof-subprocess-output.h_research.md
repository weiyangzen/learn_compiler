# Research: sources/sysprof/src/libsysprof/sysprof-subprocess-output.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-subprocess-output.h`
Purpose: public API for configuring the subprocess-output instrument. Important symbols: phase getters/setters, stdout-path and command argv/env/cwd accessors, and `sysprof_subprocess_output_new()`. Dependencies: `sysprof-instrument.h` and `sysprof-recording.h` for phase enum. Integration: lets users attach structured command-output collection to prepare/record/augment phases. Study note: property-style API matches the implementation’s GObject properties.
