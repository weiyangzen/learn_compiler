# Research: sources/lttng-tools/src/bin/lttng-sessiond/clear.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/clear.hpp`
- Purpose: declares the session clear command entry point.
- Important symbols: `cmd_clear_session(const ltt_session::locked_ref&, int *sock_fd)`.
- Dependencies: `session.hpp`.
- Integration role: exposes clear functionality to command-dispatch code.
- Risks and study notes: header guard comment ends with `CLEAT_H`, likely only a typo in the comment, not behavior-affecting.
