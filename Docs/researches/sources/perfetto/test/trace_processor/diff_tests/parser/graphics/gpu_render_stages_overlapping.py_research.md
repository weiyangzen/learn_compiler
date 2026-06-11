# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_render_stages_overlapping.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_render_stages_overlapping.py`
Purpose: minimal synthetic fixture for overlapping render-stage slices on the same hardware queue. Important configuration is a single named queue/stage plus two intervals `[100,110)` and `[105,115)` that overlap. Dependency is `synth_common`. Study note: this is a targeted overlap/nesting stressor separate from the much broader render-stage fixture.
