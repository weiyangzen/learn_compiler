# Research: sources/make/src/filedef.h

## Purpose

`filedef.h` defines GNU Make's central `struct file` target record and declares the file-database, dependency-expansion, update-state, and timestamp APIs. It is the shared schema for targets, prerequisites, command state, special-target flags, VPATH names, and implicit-rule metadata.

## Important APIs/Data Structures

- `struct file` contains target identity (`name`, `hname`, `vpath`), prerequisites, commands, stems, grouped targets, double-colon links, rename links, variable sets, parent pointers, timestamps, update/command state, and many one-bit behavioral flags.
- `enum update_status` records update result: success, none, question, or failed.
- `enum cmd_state` tracks command progression: not started, deps running, running, or finished.
- Public file-database functions include `lookup_file`, `enter_file`, `rename_file`, `rehash_file`, `init_hash_files`, and `verify_file_data_base`.
- Dependency functions include `split_prereqs`, `enter_prereqs`, `expand_deps`, `expand_extra_prereqs`, and `snap_deps`.
- Cleanup/diagnostic functions include `remove_intermediates`, `set_command_state`, `notice_finished_file`, `print_file_data_base`, `print_targets`, and `build_target_list`.
- Timestamp macros and functions define internal timestamp representation and sentinel values.

## Control Flow

The header itself has no executable flow, but it encodes expected state transitions. A file begins with unknown timestamp and `cs_not_started`/`us_none`, can be marked through parser and special-target passes, moves through dependency and command states during update, and may be renamed through the `renamed` link. The `check_renamed(file)` macro follows rename chains before using possibly stale pointers.

Timestamp macros convert between internal `FILE_TIMESTAMP` values and seconds/nanoseconds, with reserved sentinel values for unknown, nonexistent, old, and infinitely new mtimes. `file_mtime` and `file_mtime_no_search` cache through `f_mtime` unless `last_mtime` is unknown.

## Dependencies

The header includes `hash.h` and forward-declares `struct commands`, `struct dep`, `struct variable`, and `struct variable_set_list`. It assumes global type definitions for `FILE_TIMESTAMP`, `time_t`, `floc`, and integer-limit macros from the broader make internals.

## Integration Points

Nearly every source file in this subset uses `struct file`. `commands.c` reads file commands and dependencies to set automatic variables and launch jobs. `default.c` creates built-in file records. `dir.c` supports file existence checks that feed timestamp and implicit-rule decisions. `expand.c` installs file contexts for target-specific variables. `function.c` invokes file parsing through `eval` and filesystem path functions.

## Risks

`struct file` is a large shared structure, so layout or semantic changes affect parser, updater, implicit rule search, variable handling, job execution, and diagnostics. Many fields are bitfields, which saves space but makes valid combinations subtle. The command-state enum explicitly says order matters because callers compare states. Timestamp sentinel values must remain below ordinary timestamps and compatible with high-resolution packing. Callers must honor `check_renamed` after operations that can merge or rehash records.

## Test/Build Signals

Compilation across all make modules is the first signal. Runtime signals include target update state tests, file mtime caching, VPATH behavior, rename merging, double-colon rules, grouped targets, special-target flags, database printing, and high-resolution timestamp tests. Maintainer verification should confirm cached string fields and dependency stem/name invariants.
