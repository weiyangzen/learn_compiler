# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/frame_timeline_power_mode.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/frame_timeline_power_mode.py`
Purpose: focused synthetic fixture for newer frame-timeline jank categories: power-mode change in progress, non-animating, and display-not-on. It reuses the same enum scheme and event helpers as `frame_timeline_events.py` but narrows the matrix to perceptibility-tagging behavior. Dependency is `synth_common`. Study note: this file is effectively a compatibility pin for new JankType-to-string/tag mappings.
