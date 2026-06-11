# Research: sources/perfetto/src/trace_processor/tables/winscope_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/winscope_tables.py`
Purpose: broad schema module for Winscope-derived Android UI/system state: geometry primitives, input method dumps, SurfaceFlinger snapshots/transactions, ViewCapture, WM shell transitions, WindowManager state, and Protologs. Important symbols: geometry tables (`WINSCOPE_RECT_TABLE`, `WINSCOPE_TRANSFORM_TABLE`, `WINSCOPE_TRACE_RECT_TABLE`), snapshot tables with `arg_set_id`/`base64_proto_id`, hierarchical layer/window/view rows, transition participant/handler/proto tables, and `PROTOLOG_TABLE`; many are exposed through `WrappingSqlView`. Dependencies: many intra-file `CppTableId` links reuse shared rect/transform rows and snapshot parents. Integration role: turns raw Winscope proto dumps into relational state snapshots suitable for UI debugging queries. Risks/study notes: this file is large and schema-heavy, many fields are raw ints/enums without stronger typing, several tables carry raw proto references for deferred decoding, and join correctness depends on understanding per-snapshot foreign keys versus reused geometry tables.
