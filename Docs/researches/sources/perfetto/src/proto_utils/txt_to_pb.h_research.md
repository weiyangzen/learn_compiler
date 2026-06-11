# Research: sources/perfetto/src/proto_utils/txt_to_pb.h

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/proto_utils/txt_to_pb.h`
Public declarations for `TraceConfigTxtToPb` and `TraceSummarySpecTxtToPb`, both defaulting the virtual file name to `"-"` for diagnostics. The API surface is small and error-aware via `StatusOr`. Study note: callers that care about parse diagnostics can pass a real filename.
