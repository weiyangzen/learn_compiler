# Research: sources/perfetto/test/trace_processor/diff_tests/parser/art_method/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/art_method/tests.py`
Purpose: validates ART method tracing imports across classic, streaming, and v2 trace formats. Important symbols are `thread_slice`, track type `art_method_tracing`, and `extract_arg(arg_set_id, 'pathname'/'line_number')` after including `slices.with_context`. Dependencies are binary ART trace fixtures. Study note: the tests assert both semantic slice content and track typing, so parser changes that preserve slices but alter track metadata will still be caught.
