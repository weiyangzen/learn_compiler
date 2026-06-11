# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_mem_total.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_mem_total.py`
Purpose: synthetic fixture for GPU-memory-total counters across global and per-process scopes and across multiple GPU IDs. Important configuration is mixed initial counter packets and ftrace updates, including separate CPUs for some events. Integration role: feeds tests that assert counter-track scoping via `gpu` dimension args and optional process attachment. Study note: it covers both pid `0` global usage and nonzero per-process usage in the same trace.
