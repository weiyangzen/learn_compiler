# Research: sources/perfetto/test/trace_processor/diff_tests/parser/profiling/r8_retrace_compat/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/r8_retrace_compat/tests.py`
- Purpose: compatibility suite for Perfetto deobfuscation against R8 retrace semantics.
- Important symbols: `R8RetraceCompat(TestSuite)` covering inline positions, horizontal/vertical class merging, overloads, removed arguments, and staticized methods.
- Dependencies/integration: uses `stack_profile_frame` and `stack_profile_symbol` as the observable retrace output, especially `symbol_set_id`, `line_number`, and `inlined`.
- Risks/study notes: comments document the mapping semantics being modeled; `inline_positions` is the highest-signal test because it exercises line-based inline-chain reconstruction.
