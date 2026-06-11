# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_viewcapture.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_viewcapture.py`
Purpose: validates the `android.winscope.viewcapture` import path from raw snapshots to flattened view hierarchy tables and rect geometry. Important symbols are `android_viewcapture`, `android_viewcapture_view`, `trace_rect_id`, and the extra `android.winscope.rect` module used to resolve transformed rectangles/opacities for a synthetic tree. Dependencies are the viewcapture and rect modules plus the generic `args` table. Study note: the file explicitly tests de-interning failure handling (`STRING DE-INTERNING ERROR`), so parser consumers must tolerate partially broken interned strings without failing the whole import.
