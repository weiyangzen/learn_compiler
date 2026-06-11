# Research: sources/sysprof/src/libsysprof/sysprof-linux-instrument-private.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-linux-instrument-private.h`
- Purpose: private declaration for the Linux system-information instrument.
- Key symbols: final type `SysprofLinuxInstrument` and internal constructor `_sysprof_linux_instrument_new()`.
- Dependencies/integration: extends `SysprofInstrument`.
- Risks/study notes: private-only because it is orchestration infrastructure rather than a stable user-facing instrument.
