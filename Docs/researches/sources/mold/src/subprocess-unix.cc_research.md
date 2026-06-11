# Research: sources/mold/src/subprocess-unix.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/subprocess-unix.cc`
Unix subprocess helpers for latency hiding and `-run`. `fork_child` forks a parent/child pair connected by a pipe so the parent can exit quickly after the child signals readiness via `notify_parent`; `process_run_subcommand` locates `mold-wrapper.so`, sets `LD_PRELOAD`/`MOLD_PATH`, and execs either mold itself or the requested command. Dependencies are POSIX process APIs, filesystem probing, and build-time `MOLD_LIBDIR`; main risks are wrapper discovery failure, environment-sensitive behavior, and Unix-only semantics.
