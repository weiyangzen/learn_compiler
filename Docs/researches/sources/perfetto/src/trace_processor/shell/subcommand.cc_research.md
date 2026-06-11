# Research: sources/perfetto/src/trace_processor/shell/subcommand.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/subcommand.cc`
Purpose: implementation of subcommand discovery in argv.

Important symbols/configuration: `FindSubcommandInArgs` scans argv from index 1, skips flags, optionally skips the following token for flags listed in `flags_with_arg`, returns the first positional token matching a registered subcommand, and stops on the first non-matching positional token.

Dependencies/integration: used before full getopt parsing to distinguish default interactive mode from explicit subcommands.

Risks/study notes: only exact flag strings in `flags_with_arg` get argument skipping; combined short options or `--flag=value` forms are not handled here.
