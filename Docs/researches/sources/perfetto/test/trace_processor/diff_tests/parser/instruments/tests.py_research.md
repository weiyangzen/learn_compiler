# Research: sources/perfetto/test/trace_processor/diff_tests/parser/instruments/tests.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/instruments/tests.py`
Tests Apple Instruments XML/ZIP import, especially sampled stacks and symbolization. The SQL uses recursive CTEs over `instruments_sample`, `stack_profile_callsite`, `stack_profile_frame`, `stack_profile_mapping`, and `stack_profile_symbol` to reconstruct call paths and verify symbol/file/line attachment. Integration role is ensuring Instruments traces feed Perfetto’s shared stack-profile schema correctly. Risks are path-building complexity and dependence on symbol-set joins; malformed ancestry or duplicate symbols could break output ordering. Study note: compare `test_xml_stacks` vs `test_symbolized_stacks` to see raw-PC and symbolized-path modes.
