# Research: sources/make/src/file.c

## Purpose

`file.c` manages GNU Make's target file database. It owns the hash table of `struct file` records, handles target lookup/entry/renaming, parses and expands prerequisite chains, applies special targets during dependency snapping, removes intermediates, formats timestamps, and prints or verifies the file database.

## Important APIs/Data Structures

- Static `files` hash table stores `struct file` records keyed by `hname`.
- `lookup_file` and `enter_file` find or create file records, including double-colon chains.
- `rehash_file` and `rename_file` move targets to new hash names and merge duplicate records.
- `remove_intermediates(int sig)` deletes eligible intermediate files.
- `split_prereqs`, `enter_prereqs`, `expand_deps`, and `expand_extra_prereqs` parse, enter, and second-expand dependency chains.
- `snap_deps(void)` applies special targets such as `.PRECIOUS`, `.PHONY`, `.INTERMEDIATE`, `.SECONDARY`, `.NOTINTERMEDIATE`, `.IGNORE`, `.SILENT`, `.NOTPARALLEL`, `.EXPORT_ALL_VARIABLES`, and `.EXTRA_PREREQS`.
- `set_command_state` propagates command state to grouped targets.
- `file_timestamp_cons`, `file_timestamp_now`, and `file_timestamp_sprintf` convert and format internal timestamps.
- `print_file_data_base`, `print_targets`, `verify_file_data_base`, `build_target_list`, and `init_hash_files` provide diagnostics and initialization.

## Control Flow

File lookup normalizes leading `./` path components and platform-specific casing before hash lookup. File entry creates a new record unless a non-double-colon record already exists; double-colon rules chain through `prev`/`last`. Rehashing removes a record from its old hash slot, updates `hname`, and either inserts it under the new name or merges commands, dependencies, variable sets, timestamps, and status flags into an existing record.

Prerequisite handling first parses normal and order-only prerequisites, expands `%` stems for static pattern rules, and enters prerequisites into the file table unless second expansion is deferred. `expand_deps` later initializes automatic variables, expands deferred dependency text in file context, reparses it, and refreshes shuffle links if the chain changed. `snap_deps` is a late pass over special targets and all file records that finalizes flags and global behavior before updating.

## Dependencies

This file depends on `commands.h`, `debug.h`, `dep.h`, `filedef.h`, `hash.h`, `job.h`, `rule.h`, `shuffle.h`, and `variable.h`. It calls expansion functions, variable lookup, rule-pattern helpers, hash utilities, command-state and command-printing APIs, and global flags set by parsing/options.

## Integration Points

`filedef.h` exposes this module's public contract to the rest of make. `commands.c` uses `struct file` records for automatic variables and execution. `default.c` populates built-in targets through `enter_file` and `enter_prereqs`. `expand.c` and `function.c` depend on file contexts for target-specific expansion. Implicit rule search consumes file flags such as `tried_implicit`, `intermediate`, `is_explicit`, and `suffix`.

## Risks

Merging during rename is complex, especially with conflicting commands, double-colon versus single-colon targets, VPATH aliases, and target-specific variables. The `snapped_deps` global means adding targets after snapping is unsafe unless code explicitly supports resnapping. Special target precedence has hard errors for mutually exclusive states such as `.NOTINTERMEDIATE` with `.SECONDARY` or `.INTERMEDIATE`. Timestamp conversion must avoid overflow and preserve special sentinel values. `build_target_list` caches based on hash fill and can miss changes if target status changes without fill changes.

## Test/Build Signals

Relevant tests include double-colon rules, VPATH renaming, static pattern rules, second expansion, order-only prerequisites, `.EXTRA_PREREQS`, special targets, intermediate cleanup, phony targets, database printing, target listing, timestamp formatting, and shuffled dependency traversal. Assertions and `verify_file_data_base` are useful maintainer signals for strcache invariants.
