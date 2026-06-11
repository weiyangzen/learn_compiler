# Research: sources/perfetto/src/trace_processor/tables/jit_tables.py

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/tables/jit_tables.py`
Purpose: WIP schema for jitted code and its relationship to profiler frames. Important symbols: `JIT_CODE_TABLE` tracks lifetime, owning thread, address range, symbol name, optional machine code, and alias `jit_code_id`; `JIT_FRAME_TABLE` maps JIT code to `STACK_PROFILE_FRAME_TABLE`. Dependencies: references the profiler frame table and uses `Alias('id')` for join ergonomics. Integration role: provides a bridge from runtime-generated code to stack profiling and later V8 tables. Risks/study notes: file-level warning explicitly says schema is unstable; `estimated_delete_ts` is only an upper bound inferred from overlapping allocations, so lifetime analysis is approximate.
