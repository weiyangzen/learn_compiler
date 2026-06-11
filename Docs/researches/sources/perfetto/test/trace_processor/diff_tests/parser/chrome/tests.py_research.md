# Research: sources/perfetto/test/trace_processor/diff_tests/parser/chrome/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/chrome/tests.py`
Purpose: Chrome parser unit tests around `track_event.log_message` import and Chrome-thread identity handling. Important symbols are `android_logs`, interned `log_message_body`/`source_locations`, `__intrinsic_arg_set_to_json`, and `chrome_thread.is_sandboxed_tid`, which is expected to synthesize a non-real TID. Dependencies are inline `TextProto` packets with track descriptors and interned data. Risk/study note: these tests pin both default log priority behavior and a very specific synthetic-TID policy for sandboxed threads.
