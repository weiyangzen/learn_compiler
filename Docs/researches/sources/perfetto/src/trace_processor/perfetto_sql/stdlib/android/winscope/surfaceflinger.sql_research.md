# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/surfaceflinger.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/surfaceflinger.sql`
Purpose: exposes SurfaceFlinger transaction/display data and fill regions from Winscope traces. Important symbols: `android_surfaceflinger_transaction`, `android_surfaceflinger_transaction_flag`, `android_surfaceflinger_display`, and `android_winscope_fill_region`. Dependencies: intrinsic tables `__intrinsic_surfaceflinger_transaction`, `_flag`, `_display`, and `__intrinsic_winscope_fill_region`. Integration role: provides relational access to SurfaceFlinger snapshots and transaction flags, plus geometry linkage through trace rect ids. Risks/study notes: several views use `SELECT *`, so intrinsic schema drift is a compatibility hazard; semantic interpretation of `flags_id` and `transaction_type` lives outside this file.
