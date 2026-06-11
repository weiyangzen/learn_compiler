# Research: sources/perfetto/protos/perfetto/config/priority_boost/priority_boost_config.proto

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/priority_boost/priority_boost_config.proto`
Purpose: schema for elevating scheduler priority of `traced`/`traced_probes` on Linux/Android.

Important symbols/configuration:
- `PriorityBoostConfig.BoostPolicy` supports `POLICY_SCHED_OTHER` and `POLICY_SCHED_FIFO`.
- `priority` is interpreted differently by policy: inverted nice-style scale for `SCHED_OTHER`, realtime priority range for `SCHED_FIFO`.

Dependencies/integration role:
- Embedded directly in `DataSourceConfig.priority_boost` and `TraceConfig.priority_boost`.
- Consumed by tracing service/runtime components that have permission to alter scheduler settings.

Risks:
- Comments note dependence on `CAP_SYS_NICE`; configs may be valid but ineffective without privilege.
- Semantic mismatch between nice-like priorities and FIFO priorities is a footgun if callers treat `priority` uniformly.
- The comment says `'traced_probs'`, likely intended to mean `traced_probes`; even if just documentation, that typo can confuse readers.

Study notes:
- Small proto, but it has outsized operational impact because it changes system scheduling behavior rather than trace content.
- Shared placement at both trace-session and per-data-source levels suggests potentially different scopes of boost application in runtime code.
