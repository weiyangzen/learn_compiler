# Research: sources/perfetto/include/perfetto/base/thread_annotations.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/thread_annotations.h`
- Thread-safety annotation macro layer copied from Chromium/Abseil style, with optional activation only on Clang when `PERFETTO_THREAD_SAFETY_ANNOTATIONS` is enabled. It also exposes TSAN mutex hook macros when `THREAD_SANITIZER` is defined.
- Integration is documentation/static-analysis support rather than runtime logic. Risks: annotations are intentionally no-ops on most builds, and comments note use of deprecated Clang spellings for ecosystem compatibility.
