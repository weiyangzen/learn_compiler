# Research: sources/perfetto/test/cts/heapprofd_test_helper.h

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/heapprofd_test_helper.h`
Purpose: declarations for shared heapprofd CTS utilities. Important API: profile-startup/runtime helpers, trace-content assertions, random session naming, and native-bridge detection. Dependencies: trace packet generated headers. Integration role: contracts used by both malloc and ART heap tests. Study note: default parameter `enable_extra_guardrails = false` is only surfaced on startup profiling.
