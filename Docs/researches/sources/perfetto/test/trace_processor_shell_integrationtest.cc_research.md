# Research: sources/perfetto/test/trace_processor_shell_integrationtest.cc

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/trace_processor_shell_integrationtest.cc`
Purpose: end-to-end integration tests for the `trace_processor_shell` binary across classic CLI flags, new subcommands, RPC stdio server mode, export/metrics/summarize flows, metric/package extension loading, and bundle conversion with ProGuard mappings. Important symbols are helpers `ShellPath`, `WriteSimpleSystrace`, `WriteTempFile`, `RunShell`, plus local tar parsing (`ReadTarMembers`) and deobfuscation helpers (`DeobfuscationPackages`). Dependencies include Perfetto base subprocess/temp-file utilities, generated trace processor RPC protos, and `trace_processor_shell` itself. Integration role: validates user-facing CLI/backcompat translation, subcommand dispatch, RPC wire behavior, extension loading, and bundle conversion artifacts; this is high-value ABI/tooling coverage. Risks: subprocess-based tests are sensitive to help text, exit-code conventions, file layout, and platform specifics; Linux-only collision tests and `sed`-style string assertions mean output text changes can be noisy. Study by separating classic-flag translation tests from native subcommand tests and from bundle/RPC tests.
