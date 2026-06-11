# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests.py`
Purpose: main Chrome stdlib regression suite outside scroll-jank-specialized coverage.

- `ChromeStdlib(TestSuite)` tests modules for `chrome.tasks`, `chrome.histograms`, `chrome.speedometer`, `chrome.loadline_2`, and `chrome.graphics_pipeline`.
- Task tests validate task-name normalization and task-type classification, including custom navigation naming for `FrameHost::*`.
- Histogram and benchmark tests validate aggregate SQL helpers like `chrome_speedometer_score()`, `chrome_speedometer_renderer_main_utid()`, and benchmark iteration/materialized views.
- Graphics pipeline tests validate surface/display frame step extraction and relationships such as `chrome_surface_frame_id_to_first_display_id` and `chrome_graphics_pipeline_inputs_to_surface_frames`.
- Dependencies: real trace files dominate; outputs are mostly CSV or path-based golden files.
- Integration role: verifies Chrome-specific derived tables and scalar SQL functions on production traces.
- Risks: benchmark scores and frame IDs are high-sensitivity goldens; legitimate parser or metric adjustments can require widespread output updates.
- Study note: this file focuses on higher-level Chrome workloads and frame pipelines, while scroll-specific causality lives in `tests_scroll_jank.py`.
