# Research: sources/perfetto/src/traced/probes/journald/journald_data_source.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/journald/journald_data_source.cc`
Purpose: implements a journald-backed probe that dynamically loads `libsystemd`, tails local journal entries, filters by priority/identifier/unit, and writes them as trace packets. It avoids compile-time `sd-journal.h` dependency by locally declaring function-pointer typedefs and a small `sd_id128_t`.

Important symbols/configuration: `LoadSdJournalApi` `dlopen`s `libsystemd.so.0` and resolves required symbols; `Start` opens the journal, constructs match/disjunction/conjunction filters from `SystemdJournaldConfig`, seeks to tail, registers an fd watch, and drains races before returning; `ReadJournalEntries` iterates entries, sets monotonic timestamps, enumerates fields, and extracts known keys like `MESSAGE`, `SYSLOG_IDENTIFIER`, `_PID`, `_SYSTEMD_UNIT`, etc. Risks/study notes: failure paths mostly log and disable the datasource; the loaded library handle is never explicitly `dlclose`d; `Flush` emits stats by reusing the `journald_event` packet type, so consumers must distinguish normal event fields from stats fields.
