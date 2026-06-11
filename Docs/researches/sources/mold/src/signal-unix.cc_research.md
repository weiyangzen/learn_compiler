# Research: sources/mold/src/signal-unix.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/signal-unix.cc`
Unix signal/error plumbing for user-facing failure handling. `errno_string` serializes `strerror`, `cleanup` removes temporary output, and `install_signal_handler` installs a `sigaction` handler that turns SIGBUS/SIGSEGV on the mmap’d output buffer into a “disk full?” message and, for older OneTBB runtimes, emits a targeted SIGABRT warning. Integration role is process-level robustness around mmap output and unstable libtbb versions; risk is async-signal-safety limits and dependence on global buffer bounds/output temp paths being accurate.
