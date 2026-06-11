# Research: sources/perfetto/src/trace_processor/tables/slice_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/slice_tables.py`
Purpose: schema for userspace slices plus slice-adjacent Android network and callstack data. Important symbols: `SLICE_TABLE` with timing, track, category/name, hierarchy, args, thread-time and instruction counters; `ANDROID_NETWORK_PACKETS_TABLE` specializes slice rows by reusing slice IDs; `TRACK_EVENT_CALLSTACKS` maps slices/tracks to start/end callsites. Dependencies: depends on `TRACK_TABLE` and `STACK_PROFILE_CALLSITE_TABLE`, and self-references for `parent_id`. Integration role: `SLICE_TABLE` is a core event table used broadly across query surfaces and flow relationships. Risks/study notes: docs contain a malformed quoted string on `thread_dur`, Android network packets disable implicit ID generation and instead key directly off `SLICE_TABLE`, so consumers must understand inheritance-by-shared-ID rather than standalone rows.
