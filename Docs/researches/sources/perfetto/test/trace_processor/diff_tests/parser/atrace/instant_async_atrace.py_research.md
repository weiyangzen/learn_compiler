# Research: sources/perfetto/test/trace_processor/diff_tests/parser/atrace/instant_async_atrace.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/atrace/instant_async_atrace.py`
Purpose: synthetic fixture for instant async atrace events. It emits `N|pid|track|event` markers bracketed by sched switches so the parser can attribute the instant to the correct process track. Dependency is `synth_common`; output is raw serialized trace bytes. Study note: this fixture isolates instant-async semantics from begin/end async semantics.
