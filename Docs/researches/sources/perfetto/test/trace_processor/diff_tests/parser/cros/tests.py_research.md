# Research: sources/perfetto/test/trace_processor/diff_tests/parser/cros/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/cros/tests.py`
Purpose: verifies `cros_ec_sensorhub_data` ftrace import into a counter track with extracted args. Important outputs are track naming (`cros_ec.cros_ec_sensorhub_data.0`) and args `ec_num`, `ec_delta`, and `sample_ts`. Dependency is inline `TextProto` only. Integration role: a narrow regression test for ChromeOS EC sensorhub decoding.
