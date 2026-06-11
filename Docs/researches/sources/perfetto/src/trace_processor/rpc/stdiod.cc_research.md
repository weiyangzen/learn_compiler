# Research: sources/perfetto/src/trace_processor/rpc/stdiod.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/stdiod.cc`
Purpose: runs the RPC server over stdin/stdout. Important symbols are `RunStdioRpcServer`, the fixed 4 KiB read buffer, and the per-read response callback that writes all response bytes to stdout. Dependencies are `Rpc`, base file utilities, and small platform conditionals for Windows stdio constants. Integration role is the simplest transport adapter for embedding or shell-style usage. Risks/study: output write failures are fatal, and request framing correctness is delegated entirely to `Rpc::OnRpcRequest`.
