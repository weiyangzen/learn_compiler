# Research: sources/sysprof/src/libsysprof/sysprof-journald-source.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-journald-source.c`
- Purpose: custom `GSource` that watches `sd_journal` for appended entries and dispatches them through a callback.
- Key symbols: `SysprofJournaldSource` embeds `GSource`, `sd_journal*`, callback, and destroy notifier; `sysprof_journald_source_new()` opens journal, seeks to tail/current entry, obtains journal fd, and registers Unix-fd polling; dispatch runs `sd_journal_process()` and `sd_journal_next()`.
- Dependencies/integration: integrates GLib main loop with `systemd` journal APIs.
- Risks/study notes: source only reacts to appended entries, not historical replay; setup failure returns `NULL`; dispatch does not expose detailed journal errors, just keeps the source alive.
