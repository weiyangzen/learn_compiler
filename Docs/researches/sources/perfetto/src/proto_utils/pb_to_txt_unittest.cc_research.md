# Research: sources/perfetto/src/proto_utils/pb_to_txt_unittest.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/proto_utils/pb_to_txt_unittest.cc`
Round-trip-oriented tests for binary-to-text conversion. They validate empty and populated `TraceConfig`, plus `TraceSummarySpec` including nested SQL messages built via pbzero. The expected text output is exact, so these tests also lock down formatting conventions of `ProtozeroToText`. Risk: formatting changes upstream could break tests even if semantic conversion stays correct.
