# Research: sources/perfetto/src/bigtrace/worker/worker_main.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/worker_main.cc`
- Purpose: worker CLI entrypoint that configures the trace-loader registry, starts the gRPC server, and blocks serving requests.
- Important symbols/config: `ParseCommandLineOptions` supports `--socket`; default listen address is `127.0.0.1:5052`; registry hardcodes `/gcs` and `/local`.
- Dependencies/integration: wires `GcsTraceProcessorLoader`, `LocalTraceProcessorLoader`, `WorkerImpl`, and gRPC `ServerBuilder`.
- Risks/study notes: CLI error handling is permissive; invalid args only log usage and continue. No auth/TLS is configured for the gRPC server.
