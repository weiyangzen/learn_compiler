# Research: sources/perfetto/src/trace_processor/util/symbolizer/subprocess_posix.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/subprocess_posix.cc`
Purpose: POSIX implementation of `Subprocess`.

Important symbols/configuration: creates blocking pipes, forks, dup2s stdin/stdout in the child, and `execvp`s the target. Destructor kills the child with `SIGKILL` and waits. `Write`/`Read` wrap `write`/`read` with `PERFETTO_EINTR`.

Dependencies/integration: relies on UNIX process semantics and Perfetto `Pipe`.

Risks/study notes: destructor always sends `SIGKILL`; there is no graceful shutdown. Child setup does not redirect stderr separately. Command arguments are passed as mutable `char*` pointers into owned `std::string`s.
