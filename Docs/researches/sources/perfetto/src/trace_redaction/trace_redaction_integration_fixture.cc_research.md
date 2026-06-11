# Research: sources/perfetto/src/trace_redaction/trace_redaction_integration_fixture.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/trace_redaction_integration_fixture.cc`
- Purpose: shared test fixture implementation for redaction integration tests.
- Key behavior: constructor defaults source trace to `test/data/trace-redaction-general.pftrace`; `Redact` invokes `TraceRedactor::Redact` and tracks the output temp file only on success; `LoadOriginal`/`LoadRedacted` read raw trace bytes; `CreateTraceProcessor` builds and EOF-finalizes a trace processor from in-memory bytes.
- Dependencies/integration: uses `TmpDirTree`, `ReadFile`, and trace processor parser APIs; widely reused by integration tests in this subset.
- Risks/study notes: failure in parsing/redaction produces `nullptr`/error statuses without additional diagnostics; fixture design encourages tests to share one canonical trace, which comments already flag as brittle.
