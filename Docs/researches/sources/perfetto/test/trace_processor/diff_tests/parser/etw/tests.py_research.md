# Research: sources/perfetto/test/trace_processor/diff_tests/parser/etw/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/etw/tests.py`
Purpose: validates ETW file-I/O event correlation into slices with arg sets for create, directory enumeration, set-information, read/write, simple ops, unmatched pairs, and missing IRP cases. Important symbols are `file_io_*` ETW payload types, IRP-based start/end matching, and fallback slice names like `EndOperation` plus `"Missing Event"` args. Dependencies are inline `TextProto` ETW packets and the generic `slice`/`args` tables. Study note: the negative tests show the parser is expected to preserve orphaned events rather than drop them.
