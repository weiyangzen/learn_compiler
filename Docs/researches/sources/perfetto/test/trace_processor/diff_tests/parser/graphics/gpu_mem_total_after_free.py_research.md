# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_mem_total_after_free.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_mem_total_after_free.py`
Purpose: regression fixture for ignoring `gpu_mem_total` updates after a process has been freed. Important events are the initial and ftrace memory samples, `add_process_free`, and a late post-free update that should be dropped. Dependency is `synth_common`. Risk/study note: the comment references a historical bug; the test contract is that stale pid reuse must not resurrect the old process’s GPU-memory track.
