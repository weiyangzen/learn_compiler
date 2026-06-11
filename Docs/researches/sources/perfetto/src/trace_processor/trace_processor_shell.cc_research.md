# Research: sources/perfetto/src/trace_processor/trace_processor_shell.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_processor_shell.cc`
- Purpose: CLI frontend for trace processor. It supports both the newer subcommand model and the legacy flat-flag interface, translating classic flags into subcommand invocations.
- Important symbols: `CommandLineOptions`, `ParseCommandLineOptions`, `PrintSubcommandHelp`, `PrintClassicUsage`, `DefaultPlatformInterface`, `TraceProcessorShell::Run`, `TraceProcessorShellMain`.
- Configuration/build flags: HTTP support is gated by `PERFETTO_TP_HTTPD`; signal/header/platform behavior varies by OS macros. Many CLI options map to runtime parser/SQL config such as `--full-sort`, `--no-ftrace-raw`, `--dev`, `--override-stdlib`, summary flags, and metric extension flags.
- Dependencies: protobuf text parsing headers, shell subcommand classes, RPC/httpd/stdiod backends, trace loading helpers, metatrace parsing, symbolizer DB hooks, and base getopt/string/file/version utilities.
- Integration role: dispatches to shell subcommands, creates/loads `TraceProcessor`, prepares metric-extension descriptor pools for subcommands, and preserves backward compatibility by synthesizing argv for the new parser.
- Risks: dual CLI systems increase maintenance cost and ambiguity. The code explicitly works around non-GNU `getopt` behavior on Windows by ordering synthesized flags before positional mode arguments. Help/version/error paths use `exit`, so this file is more process-oriented than library-friendly.
