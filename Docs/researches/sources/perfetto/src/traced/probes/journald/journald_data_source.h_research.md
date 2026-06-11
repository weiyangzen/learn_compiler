# Research: sources/perfetto/src/traced/probes/journald/journald_data_source.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/journald/journald_data_source.h`
Purpose: declares the journald datasource, configuration-derived filters, and simple `Stats` counters. It forward-declares `sd_journal` and hides the dynamically loaded API behind a private `SdJournalApi` struct.

Integration role: standard `ProbesDataSource` subclass with fd-watch-driven ingestion and explicit `Flush`. Study note: the header exposes `stats()` for tests/inspection but keeps all journald API details private.
