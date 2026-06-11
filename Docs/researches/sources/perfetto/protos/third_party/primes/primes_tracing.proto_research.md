# Research: sources/perfetto/protos/third_party/primes/primes_tracing.proto

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/primes/primes_tracing.proto`
Purpose: proto2 fork of a Primes/iOS tracing format for critical-path style traces inside Perfetto.

Important symbols/configuration: root `Trace` contains `id`, `name`, `start_time`, `duration`, repeated `TraceEdge`, and `root_call_site`. `TraceEdge` encodes `SliceBegin`, `SliceEnd`, or `Mark` via `oneof type`; `TraceEntityDetails` stores causal structure (`parent_id`, `follows_from_ids`, `flow_ids`) plus `CallSite`. Execution context metadata lives on `SliceBegin` (`thread_id`, `executor_*`, CPU times).

Dependencies/integration: self-contained schema under `perfetto.third_party.primes`; designed for consumers that reconstruct trace graphs by sorting edges by `(id, type)` and resolving only backward references.

Risks/study notes: comments define semantic ordering constraints not enforced by the wire format: referenced IDs must be numerically smaller, `thread_id`/`executor_id` zero is invalid, and executor semantics differ by `ExecutorType`. Reserved field numbers preserve compatibility with upstream Primes while intentionally dropping fields Perfetto does not use.
