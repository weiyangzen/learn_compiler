# Research: sources/make/src/commands.c

## Purpose

`commands.c` implements GNU Make recipe handling for targets. It prepares automatic variables for a target, splits stored recipe text into executable command lines, starts recipe execution through the job subsystem, handles fatal signals, and deletes partially updated targets when interruption or child failure requires cleanup.

## Important APIs/Data Structures

- `set_file_variables(struct file *file, const char *stem)` defines automatic variables for a target: `$<`, `$*`, `$@`, `$%`, `$+`, `$^`, `$?`, and `$|`.
- `chop_commands(struct commands *cmds)` lazily converts `cmds->commands` into `cmds->command_lines`, sets per-line `lines_flags`, and marks `any_recurse`.
- `execute_file_commands(struct file *file)` initializes file variables, unloads loaded objects if needed, and delegates execution to `new_job`.
- `fatal_error_signal(int sig)` is the signal cleanup path for terminating children, clearing jobserver/output state, and removing intermediates.
- `delete_child_targets(struct child *child)` deletes the main target and `also_make` targets after failure/interruption.
- `print_commands(const struct commands *cmds)` emits database-style recipe diagnostics.
- Internal dependency hashing functions support duplicate suppression while building `$^`, `$?`, and `$|`.

## Control Flow

Automatic variable setup first handles archive-member syntax, computes the target stem when no explicit stem is passed, finds the first ordinary prerequisite for `$<`, and then builds prerequisite-list variables. `$+` preserves duplicate normal prerequisites; `$^`, `$?`, and `$|` use a temporary hash to suppress duplicates and reconcile prerequisites that appear as both order-only and normal.

Recipe chopping is lazy. With `.ONESHELL`, the full recipe is one line with a trailing newline stripped. Otherwise the function walks recipe text and treats escaped newlines as continuations. It then scans command prefixes `+`, `@`, and `-`, and also marks recursive commands when `$(MAKE)` or `${MAKE}` appears.

`execute_file_commands` short-circuits whitespace-only recipes as successful, then initializes target-specific variables, applies automatic variables, unloads a loaded object target if supported, and calls `new_job`. Signal handling sets default signal disposition, clears temp/input/output/jobserver state, sends termination signals to local or remote children as appropriate, reaps children, removes intermediates, and exits or re-raises the signal.

## Dependencies

This file depends on `commands.h`, `dep.h`, `filedef.h`, `job.h`, `os.h`, and `variable.h`. It uses the file database (`struct file`, `default_file`, `enter_file`, `remove_intermediates`, `set_command_state`, `notice_finished_file`), dependency chains (`struct dep`, `dep_name`), job state (`children`, `reap_children`, `new_job`, `job_slots_used`), variable definition APIs, archive helpers when enabled, and platform-specific Windows signal support.

## Integration Points

The file is the bridge between parsed target metadata and the job executor. `file.c` and rule parsing populate `struct file` and `struct commands`; this file prepares command state for `job.c`. Automatic variables created here are consumed by recipe expansion and child environment construction. The cleanup paths coordinate with intermediate-file tracking in `file.c`, remote execution hooks, output synchronization, and jobserver management.

## Risks

Automatic-variable construction is sensitive to duplicate prerequisites, archive-member names, order-only prerequisites, and secondary expansion flags. Static buffers used for `$+`, `$?`, and `$|` are reused across calls and assume non-concurrent make execution. `chop_commands` must preserve escaped-newline semantics and detect recursion accurately or parallel/recursive make behavior changes. Signal handling performs broad cleanup while in a fatal path; non-reentrant operations, platform differences, and child reaping races are major hazards.

## Test/Build Signals

Relevant signals include tests for automatic variables, archive member rules, order-only prerequisites, `.ONESHELL`, command prefixes, recursive make detection, interrupt cleanup, failed recipe target deletion, `.PRECIOUS`, `.PHONY`, and intermediate-file removal. Build coverage should include POSIX and Windows/DOS/VMS conditionals where possible, especially Ctrl+C/SIGTERM behavior and archive-specific code.
