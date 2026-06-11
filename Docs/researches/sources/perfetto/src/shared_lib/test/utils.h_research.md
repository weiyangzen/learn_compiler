# Research: sources/perfetto/src/shared_lib/test/utils.h

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/test/utils.h`
Purpose: test support header defining `WaitableEvent`, RAII `TracingSession`, protobuf field views/iterators, and GTest matchers around `PerfettoPbDecoderField`. Important symbols are `FieldViewBase`, `FieldView`, `IdFieldView`, `PbField`, `MsgField`, `StringField`, and numeric field matchers; dependencies are the public decoder ABI and GTest/GMock; integration role is making raw protobuf assertions ergonomic in shared-lib tests; risks/study notes: malformed/non-delimited nested-field construction calls `abort()`, and `size()/ok()` re-decode linearly on each call.
