# Research: sources/perfetto/src/trace_processor/trace_database_integrationtest.cc

Source group: `group-007537-e6adf2c8c22a`
Grouped report: `Docs/researches/groups/group-007537-e6adf2c8c22a_research.md`

## `sources/perfetto/src/trace_processor/trace_database_integrationtest.cc`
Purpose: large integration test suite for trace loading, SQL/query features, metric/module registration, error reporting, restore/reset semantics, fuzz-regression traces, and UUID generation. Important symbols/configuration: `TraceProcessorIntegrationTest` fixture with randomized chunked `LoadTrace`, helper `Query`, `RestoreInitialTables`, and many targeted tests for metric skipping, trace bounds, hash/demangle functions, malformed traces, package registration clashes, and runtime SQL object cleanup. Dependencies: the public TP API (`TraceProcessor`, iterators, status, blobs), pbzero descriptor decoders, test trace data, and Perfetto SQL runtime features. Integration role: this is the main end-to-end contract test for ingestion plus SQL environment behavior. Risks/study notes: many tests depend on exact row counts, trace fixture contents, and formatted traceback strings, making them brittle to benign parser/schema changes; conditional disabling around DCHECK/LLVM demangling highlights platform/build sensitivity.
