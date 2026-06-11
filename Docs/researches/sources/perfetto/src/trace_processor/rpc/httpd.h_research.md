# Research: sources/perfetto/src/trace_processor/rpc/httpd.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/httpd.h`
Purpose: declares `RunHttpRPCServer`. Important API inputs are `Rpc&`, listen IP, port string, and additional CORS origins. Integration role is a blocking server bootstrap entrypoint. Risks/study: comments make clear it takes over the calling thread, which matters for embedding.
