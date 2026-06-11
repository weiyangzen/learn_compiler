# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_counters_forwards_looking.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_counters_forwards_looking.py`
Purpose: synthetic fixture for `value_direction=FORWARDS_LOOKING` in GPU counter specs. Important symbol is the enum value `2` for forwards-looking semantics and the sample pattern `100,0,0,50` used to distinguish forward-looking from backwards-looking timestamp shifting. Dependency is `synth_common`. Study note: this is a semantics test for sample alignment, not for counter naming.
