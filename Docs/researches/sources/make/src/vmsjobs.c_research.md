# Research: sources/make/src/vmsjobs.c

## Purpose

`vmsjobs.c` is the OpenVMS job execution backend included by `job.c`. It translates make recipe commands into DCL command strings or command files, spawns child processes with `lib$spawn()`, handles VMS event flags and Ctrl-Y, maps child statuses, and exports make's environment as DCL symbols.

## Important APIs and Data Structures

- `child_execute_job(struct childbase *child, int good_stdin, char *argv)` is the main execution entry point.
- `vmsHandleChildTerm()` updates child state, frees event flags and command files, interprets status, and notifies the file layer.
- `vmsWaitForChildren()` waits on the active event-flag mask.
- `vms_strsignal()` formats VMS or spawn status text.
- `struct token_info` carries parser output buffer, source pointer, token length, parse error, and command-file requirement.
- Token parsers include `posix_parse_sq()`, `posix_parse_dq()`, `vms_parse_quotes()`, `posix_parse_dollar()`, `parse_text()`, and `parse_char()`.
- `build_vms_cmd()` joins tokens into a DCL descriptor and handles built-ins such as `builtin_cd` and `exit`.

## Control Flow

`child_execute_job()` trims empty commands, creates a process name, tokenizes the recipe with VMS and Unix-simulation rules, marks commands requiring DCL `PIPE` or a command file, records append redirection targets, and calls `build_vms_cmd()`. If the command is empty or only a handled built-in, it completes the child without spawning.

For long lines, forced command-file mode, append redirection, or symbol substitution, it writes a temporary `.com` file with verification preservation, error handling, append-redirection prolog/epilog, the command body, and an exit status bridge. It allocates an event flag, exports child environment entries as DCL symbols, spawns with `CLI$M_NOWAIT`, waits or registers an AST depending on build mode, restores symbols, frees descriptors, and returns a make-specific success pid marker or `-1`.

## Dependencies

The file depends on VMS headers and services including descriptors, CLI definitions, status codes, event flags, terminal I/O ASTs, `LIB$GET_EF`, `SYS$CLREF`, `sys$wflor`, `sys$waitfr`, `lib$spawn`, `sys$delprc`, and control handling. It also relies on `job.c` static state and helpers because it is included into that compilation unit: `children`, `fatal_signal_mask`, `notice_finished_file()`, `get_tmpfile()`, debug macros, and child/file structures. It calls `vmsify()`, `vms_putenv_symbol()`, and `vms_restore_symbol()`.

## Integration Points

This backend is the bridge between make recipes and OpenVMS DCL. It integrates with the generic job scheduler, file command state, signal handling, temporary command-file management, environment construction from `variable.c`, VMS symbol export, and path conversion for DCL redirection.

## Risks

Parsing shell-like syntax into DCL is highly fragile: quotes, lexical functions, dollar substitution, pipes, comments, append redirection, and assignment hacks all interact. Several token and line limits are hard-coded around DCL/CRTL limits. The file manipulates static `job.c` state and process-wide Ctrl-Y handling, so errors can affect all children. Environment export through DCL symbols must always be restored. Command-file generation must preserve user command status while reporting redirection setup failures correctly.

## Test and Build Signals

Signals include VMS recipe execution tests for simple commands, empty commands, `cd`, explicit `exit`, quotes, `$` substitution, comments, pipes, semicolons, `<`, `>`, `>>`, long commands, forced command files, Ctrl-C/Ctrl-Y interruption, recursive make, child environment visibility, and cleanup of temporary command files and DCL symbols.
