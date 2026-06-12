# Research: sources/make/src/commands.h

## Purpose

`commands.h` declares the recipe metadata structure and public command-processing interface used by GNU Make target records and job execution. It is the compact contract between parser/file-database code that stores recipes and command/job code that expands, splits, prints, executes, or cleans them up.

## Important APIs/Data Structures

- `struct commands` stores recipe source location, raw command text, chopped command lines, per-line flags, line count, recipe prefix character, and whether any line is recursive.
- `COMMANDS_RECURSE`, `COMMANDS_SILENT`, and `COMMANDS_NOERROR` are bit flags for `lines_flags` and target-level command modifiers.
- `fatal_error_signal(int sig)` handles fatal signal cleanup.
- `execute_file_commands(struct file *file)` starts a target's recipe execution.
- `print_commands(const struct commands *cmds)` prints stored recipes for database output.
- `delete_child_targets(struct child *child)` removes targets associated with a failed/interrupted child.
- `chop_commands(struct commands *cmds)` tokenizes raw recipe text into logical lines and flags.
- `set_file_variables(struct file *file, const char *stem)` defines automatic variables for a target.

## Control Flow

The header has no executable control flow, but it defines the life cycle expected by the implementation. A `struct commands` begins with raw `commands` text and `command_lines == NULL`. `chop_commands` fills `command_lines`, `lines_flags`, `ncommand_lines`, and `any_recurse`. Before execution, `execute_file_commands` and `set_file_variables` use the owning `struct file` to initialize recipe expansion state. On diagnostics or database printing, `print_commands` reconstructs recipe output from the raw command string.

## Dependencies

The structure embeds `floc`, which comes from the broader make internal headers. It forward-declares `struct file` and `struct child` rather than including their full definitions, keeping the header light. Consumers must include the internal type definitions before using fields that depend on `floc`.

## Integration Points

`struct file` in `filedef.h` points to `struct commands` through its `cmds` field and uses `command_flags` with the same command flag constants. `default.c` creates built-in `struct commands` entries for default suffix rules. `commands.c` implements the declared API. `job.c` consumes chopped command lines and flags when launching recipe children.

## Risks

The `ncommand_lines` field is `unsigned short`, so implementations must guard against recipes with too many logical lines. `lines_flags` is an `unsigned char *`, so new command flags must fit in one byte or the representation must change. The `recipe_prefix` field is mutable and printed through database output; inconsistent initialization can affect recipe display or parsing semantics. Because the header exposes structure layout, changes have broad compile-time impact across parser, file database, and job execution code.

## Test/Build Signals

Useful signals include successful compilation of all command consumers, database output showing correct recipe prefixes and source locations, recipe line splitting tests, command-prefix behavior tests for `@`, `-`, and `+`, and recursive make tests that validate `COMMANDS_RECURSE` propagation.
