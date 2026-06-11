# Research: sources/perfetto/python/perfetto/trace_processor/api.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_processor/api.py`
Purpose: main high-level Python binding for launching/connecting to `trace_processor`, loading a single trace, querying SQL, and decoding metric/summary protos.

Important symbols/configuration: `SqlPackage` models extra SQL package injection; `TraceProcessorConfig` carries binary path, port policy, verbosity, raw ftrace ingestion, dev features, resolver registry, startup timeout, extra flags, and SQL packages. `TraceProcessor` wires `PLATFORM_DELEGATE`, `ProtoFactory`, resolver-based trace loading, `query`, `metric`, `trace_summary`, metatrace controls, context-manager support, and subprocess cleanup.

Dependencies/integration: depends on `TraceProcessorHttp` for RPC, `load_shell` to spawn the backend, `ResolverRegistry` to normalize file/generator/URI inputs, and `ProtoFactory` to decode binary responses. It is the public integration point most tests and tools consume.

Risks/study notes: `config: TraceProcessorConfig = TraceProcessorConfig()` is a shared default instance pattern. `close()` assumes `self.http.conn` exists if `http` exists; subprocess lifecycle and destructor cleanup are best-effort and can be fragile during interpreter shutdown.
