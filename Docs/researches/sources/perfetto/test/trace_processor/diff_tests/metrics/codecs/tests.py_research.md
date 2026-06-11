# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/codecs/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/codecs/tests.py`
Purpose: smoke-test for codec metrics on a frame-decoder trace. Important symbols: `Codecs.test_codecs_framedecoder_metric`, `Metric('codec_metrics')`, trace `codec-framedecoder-trace.pftrace`, and golden output path `codec-framedecoder-trace.out`. Dependencies/integration: minimal diff-test harness usage, delegating all logic to the metric implementation. Risks/study notes: this file gives almost no semantic detail beyond metric wiring; study the `.out` file for asserted fields.
