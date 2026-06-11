# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/metadata.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/metadata.sql`
Purpose: exposes Chrome hardware class metadata via a simple function. Important symbols: `chrome_hardware_class()` selecting `str_value` where `metadata.name = "cr-hardware-class"`. Dependencies: `metadata` table. Integration role: convenience accessor used by other Chrome metrics, notably scroll-jank v3. Risks/study notes: returns at most one matching row implicitly; missing metadata yields `NULL`.
