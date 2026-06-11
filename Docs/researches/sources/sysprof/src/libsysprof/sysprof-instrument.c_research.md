# Research: sources/sysprof/src/libsysprof/sysprof-instrument.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-instrument.c`
- Purpose: base implementation and multi-instrument orchestration for the recording pipeline.
- Key symbols: abstract `SysprofInstrument` type; default virtuals return successful `DexFuture`s; `_sysprof_instruments_acquire_policy()` deduplicates policy strings and optionally authorizes them with polkit; `_sysprof_instruments_prepare/record/augment/process_started()` aggregate futures with `dex_future_allv`.
- Dependencies/integration: central glue between instrument subclasses, `SysprofRecording`, `libdex`, system D-Bus, and optional polkit.
- Risks/study notes: `_sysprof_instrument_record()` asserts `G_IS_CANCELLABLE(cancellable)` rather than accepting `NULL`, so record implementations are called with a stricter contract than some public APIs suggest; policy dedup is O(n²) over strings but expected list size is probably small.
