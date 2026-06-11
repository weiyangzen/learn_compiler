# Research: sources/perfetto/src/bigtrace/orchestrator/orchestrator_main.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/orchestrator/orchestrator_main.cc`
- Purpose: CLI entrypoint that parses orchestrator options, builds a load-balanced gRPC channel to workers, instantiates `OrchestratorImpl`, and serves gRPC.
- Important symbols/config: `CommandLineOptions`, `ParseCommandLineOptions`, `OrchestratorMain`; supports either `-w/-p/-n` generated worker addresses or `-l` explicit list, plus optional name resolution scheme and concurrency pool size.
- Dependencies/integration: uses Perfetto getopt/status helpers, gRPC channel/server APIs, and `base::Join`.
- Risks/study notes: CLI validation is minimal and relies on `atoi`; help text says `thread_pool_size` but runtime value is passed as `max_query_concurrency`. The gRPC client uses `round_robin` with unlimited receive size.
