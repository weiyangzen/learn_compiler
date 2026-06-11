# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-ust-statedump.c

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-ust-statedump.c`
- Purpose: implements process statedump emission for procname and loaded binary metadata, and tracks shared-library load/unload state over time.
- Important symbols: `dl_state_table` caches loadable-object state keyed by base address hash; `extract_bin_info_events()` walks `dl_iterate_phdr`; `lttng_ust_dl_update()` performs mark-and-sweep state refresh; `do_lttng_ust_statedump()` emits `start`, procname/base-address info, then `end`.
- Data handling: `bin_info_data` carries resolved path, build-id/debug-link info, memory size, PIC flag, and vDSO state; `get_elf_info()` enriches non-vDSO entries from ELF metadata.
- Dependencies: uses ELF helpers, environment accessors, session iteration from the event subsystem, the statedump provider header, and a separate `lttng_ust_lib` provider via `ust_lib.h`.
- Integration role: called from the communication layer when a session is enabled and statedump is pending; it emits data only into sessions owned by the current listener thread and flagged pending.
- Risks: interaction with the dynamic loader is delicate. The code intentionally nests `ust_lock` inside dl iteration and defers work to avoid loader-lock deadlocks. State tracking is mark-and-sweep based, so incorrect marking/unmarking would cause duplicate load events or missed unloads.
- Study notes: there are two related outputs here: one-time/session-scoped statedump events (`lttng_ust_statedump`) and ongoing library load/unload events (`lttng_ust_lib`). The environment flags allow disabling either procname or base-address dumping for troubleshooting/privacy reasons.
