# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/callstacks/symbolize.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/callstacks/symbolize.sql`
Purpose: wraps intrinsic LLVM symbolization into a reusable macro for arbitrary frame tables. Important symbols: macro `_callstack_frame_symbolize(frames)` and use of `__intrinsic_symbolize`, `__intrinsic_symbolize_agg`, `__intrinsic_table_ptr`, and `__intrinsic_table_ptr_bind` to project dynamic result columns. Dependencies: requires input columns `file_name`, `rel_pc`, `mapping_id`, and `address`; relies on symbolizer intrinsics. Integration role: low-level adapter from raw frame addresses to `(function_name, file_name, line_number, mapping_id, address)` rows. Risks/study notes: all typing/column binding is positional through `c0..c4`, so intrinsic result-shape changes would break this macro.
