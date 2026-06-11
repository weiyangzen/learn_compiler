# Research: sources/mold/src/subprocess-win32.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/subprocess-win32.cc`
Windows stubs for the subprocess hooks. `fork_child` and `notify_parent` are no-ops, and `process_run_subcommand` hard-fails because `-run` is Unix-only. Integration-wise this preserves a common template interface across platforms; risk is only feature disparity.
