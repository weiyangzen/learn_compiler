# Research: sources/perfetto/test/trace_processor/diff_tests/parser/etm/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/etm/tests.py`
Purpose: coverage for ETM import, intrinsic ETM decode tables, instruction iteration, metadata lookup, and timestamp/cycle-count bookkeeping. Important configuration includes `module_dependencies=['etm']` and `register_files_dir=DataPath('simpleperf/bin')`, plus intrinsic tables like `__intrinsic_etm_v4_session`, `__intrinsic_etm_decode_chunk`, and `_linux_perf_etm_metadata`. Dependencies are simpleperf `.perf` traces and register binaries. Risk/study note: this suite depends on optional module wiring and external register files, so failures can be environmental as well as parser-related.
