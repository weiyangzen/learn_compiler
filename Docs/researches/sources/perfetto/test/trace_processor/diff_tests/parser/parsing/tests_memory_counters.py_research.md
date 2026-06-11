# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_memory_counters.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_memory_counters.py`
Memory-counter-focused parsing suite. It tests NULL filtering semantics on `args.string_value`, row count stability for a large `memory_counters.pb`, global memory counters like `MemAvailable`, synthetic `ion_stat`, and slab-info counters with dimension args. Dependencies are the general counter schema plus `EXTRACT_ARG`, `cast_int!`, and helper SQL files. Integration role is validating imported memory counters beyond RSS-specific logic. Risk: row-count assertions are brittle to fixture regeneration, and string/null tests are about SQL semantics as much as parsing.
