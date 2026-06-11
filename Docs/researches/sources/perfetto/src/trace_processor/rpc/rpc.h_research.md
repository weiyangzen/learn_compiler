# Research: sources/perfetto/src/trace_processor/rpc/rpc.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/rpc.h`
Purpose: declares the RPC façade around `TraceProcessor`, both for the byte-pipe protocol and legacy per-method endpoints. Important API areas are `OnRpcRequest`, `SetRpcResponseFunction`, `Parse`, `NotifyEndOfFile`, `Query`, metric/summary/metatrace calls, `RestoreInitialTables`, and the summarizer-related internal state. Integration role is the central protocol boundary reused by HTTP, stdio, WASM bridge, and any other transport. Risks/study: comments clearly separate the newer framed pipe protocol from the older REST/WASM surfaces; state includes sequence ids, progress counters, EOF/reset state, and a live map of summarizers keyed by caller-chosen ids.
