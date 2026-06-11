# Research: sources/perfetto/src/trace_processor/tables/etm_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/etm_tables.py`
Purpose: declares tables for ETM/perf-style binary ingestion plus file metadata. Important symbols: `ETM_V4_CONFIGURATION`, `ETM_V4_SESSION`, `ETM_V4_CHUNK`, `FILE_TABLE`, and `ELF_FILE_TABLE`; noteworthy flags are `SET_ID` groupings on ETM configuration/chunk sets and post-finalization access on session/chunk relationships. Dependencies: ETM session rows reference configuration rows; chunk rows reference sessions; ELF rows reference `FILE_TABLE`. Integration role: models ETM capture topology and also introduces a generic intrinsic file/ELF layer that other modules reuse, notably perf mmap records. Risks/study notes: `FILE_TABLE`/`ELF_FILE_TABLE` docs mention columns (`parent_id`, `processing_order`) that are not actually defined here, suggesting doc drift or overlap with `TRACE_FILE_TABLE`; `ETM_V4_CHUNK.session_id` documentation appears to point at the wrong join target.
