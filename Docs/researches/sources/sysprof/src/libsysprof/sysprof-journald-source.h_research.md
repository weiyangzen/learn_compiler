# Research: sources/sysprof/src/libsysprof/sysprof-journald-source.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-journald-source.h`
- Purpose: public-ish constructor/type contract for the journald-backed `GSource`.
- Key symbols: callback typedef `SysprofJournaldSourceFunc` and `sysprof_journald_source_new()`.
- Dependencies/integration: callers receive a raw `GSource*` and must attach/manage it with the GLib main context.
- Risks/study notes: callback returns `gboolean`, so it controls continued dispatch in the usual `GSource` style.
