# Research: sources/sysprof/src/libsysprof/sysprof-instrument-private.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-instrument-private.h`
- Purpose: private vtable and orchestration declarations for recording instruments.
- Key symbols: `SysprofInstrumentClass` virtuals for `list_required_policy`, `set_connection`, `prepare`, `record`, `augment`, `process_started`; helper fan-out functions `_sysprof_instruments_*`.
- Dependencies/integration: ties instruments to `SysprofRecording`, `GDBusConnection`, and `DexFuture`-based async execution.
- Risks/study notes: lifecycle is split into prepare/record/augment/process-started phases, which is the core extension contract for instrument implementations.
