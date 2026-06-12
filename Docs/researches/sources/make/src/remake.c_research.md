# Research: sources/make/src/remake.c

## Purpose

`remake.c` is GNU Make's dependency update engine. It walks goal chains, decides whether targets are out of date, recursively updates prerequisites, runs or touches recipes, handles makefile rebuilding, caches file modification times, resolves VPATH/library searches, and records final update status.

## Important APIs/Data Structures

- `commands_started` counts recipe starts, including dry-run-equivalent starts.
- `goal_list`, `goal_dep`, and `considered` manage current goal rebuilding and graph-pruning passes.
- `update_goal_chain()` is the public driver for rebuilding a goal dependency chain.
- `notice_finished_file()` records recipe completion, timestamp effects, double-colon propagation, and grouped-target status.
- `f_mtime()` is the public timestamp resolver and cache updater.
- Important internals include `update_file()`, `update_file_1()`, `check_dep()`, `remake_file()`, `touch_file()`, `name_mtime()`, `library_search()`, `complain()`, and `check_also_make()`.
- The macros `start_updating`, `finish_updating`, and `is_updating` normalize double-colon files when detecting recursive dependency cycles.

## Control Flow

`update_goal_chain()` copies the requested goal list, increments `considered`, starts any waiting jobs, reaps children, and repeatedly scans goals until all are updated or stopped. Each goal can use a shuffled dependency pointer (`shuf`) and respects `.WAIT`. Double-colon entries are considered in sequence. When a goal finishes, the function prints up-to-date/no-work messages when appropriate and removes it from the active chain.

`update_file()` prunes repeated visits in the same pass, then runs `update_file_1()` across the double-colon chain. `update_file_1()` determines the current target timestamp, tries implicit/default recipes when needed, recursively checks prerequisites with `check_dep()`, handles circular dependency removal, waits for running prerequisites, compares prerequisite timestamps, and calls `remake_file()` if the target must be rebuilt.

`remake_file()` either reports success/failure for targets with no commands or starts commands with `execute_file_commands()`. `notice_finished_file()` finalizes state, performs `-t` touching, propagates timestamps to double-colon entries, updates grouped peers, and warns if implicit grouped peer targets were not created.

## Dependencies

This file includes `commands.h`, `debug.h`, `dep.h`, `filedef.h`, `job.h`, `variable.h`, and `warning.h`. It depends on job scheduling/reaping, implicit-rule search, command execution, archive-member helpers, VPATH/GPATH search, file database rename/rehash logic, timestamp abstractions, and global option flags such as `touch_flag`, `question_flag`, `just_print_flag`, `keep_going_flag`, and `rebuilding_makefiles`.

## Integration Points

- Consumes targets, dependencies, recipes, grouped-target peers, and special flags populated by `read.c`.
- Uses implicit pattern rules prepared by `rule.c` through `try_implicit_rule()`.
- Honors dependency ordering data optionally populated by `shuffle.c` through `dep->shuf`.
- Coordinates with the job layer through `start_waiting_jobs()`, `reap_children()`, `execute_file_commands()`, and command states.
- Rebuilds included makefiles from the `goaldep` chain produced by the parser and reports delayed include errors through `show_goal_error()`.

## Risks

- Graph pruning via `considered` must interact correctly with asynchronous jobs; stale pruning can skip work after child state changes.
- Double-colon and grouped-target state propagation is subtle because targets share names but may have distinct rule records or peers.
- Circular dependency removal defers freeing some dependencies because recursive callers may still hold references.
- Timestamp comparisons depend on special sentinels such as `UNKNOWN_MTIME`, `NEW_MTIME`, `OLD_MTIME`, and `NONEXISTENT_MTIME`.
- VPATH/GPATH rename versus deferred rehash affects later target identity and rebuild decisions.
- `-n`, `-q`, `-t`, recursive commands, and makefile rebuilding override normal update behavior.

## Test/Build Signals

- Tests should exercise ordinary, phony, intermediate, order-only, grouped, double-colon, and `.WAIT` prerequisites.
- Rebuild-status tests should cover `-n`, `-q`, `-t`, `-k`, makefile remaking, failed includes, and default recipes.
- Timestamp tests should cover VPATH/GPATH, archive members, `-l` library lookup, low-resolution timestamps, symlink mtimes, and future-clock warnings.
- Build signals include correct "up to date" versus "nothing to be done" messages, no duplicate parallel double-colon recipe execution, and correct failure propagation.
