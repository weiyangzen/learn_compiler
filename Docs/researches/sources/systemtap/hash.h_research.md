# Research: sources/systemtap/hash.h

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/hash.h`
Purpose: public declarations for hash/cache path computation used by the session pipeline. Important items are `MODULE_NAME_LEN` and the `find_script_hash`, `find_stapconf_hash`, `find_tracequery_hash`, `find_typequery_hash`, and `find_uprobes_hash` APIs; it depends on `systemtap_session` being visible from includers. Integration role is small but important: callers use it to derive module names and cache filenames consistent with kernel module length limits.
