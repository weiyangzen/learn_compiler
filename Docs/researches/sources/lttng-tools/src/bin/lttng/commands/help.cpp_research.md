# Research: sources/lttng-tools/src/bin/lttng/commands/help.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/help.cpp`
- Purpose: implements `lttng help`, either showing top-level help or dispatching `--help` to a named subcommand.
- Important symbols/configuration: embedded `lttng_help_msg`; `long_options[]`; `cmd_help(int argc, const char **argv, const struct cmd_struct commands[])`.
- Dependencies: `utils_show_help()` for the top-level manpage/help path, `cmd_struct` dispatch table from `command.hpp`, and `popt`.
- Integration role: command router rather than a tracing operation. It validates the requested command name against the registered command table and reuses each command’s own `--help` implementation.
- Risks: no fallback for aliases beyond exact `cmd->name` match; assumes subcommands accept the synthetic argv `{"name", "--help"}`; otherwise simple and low-risk.
- Study notes: useful for understanding how the command table is expected to expose help: every command function must tolerate a short synthetic invocation.
