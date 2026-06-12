# Research: sources/make/src/main.c

## Purpose

`main.c` is the top-level driver for GNU Make. It owns process startup, option parsing, global mode flags, environment import, makefile loading and remaking, jobserver/output-sync setup, goal selection, final build execution, and orderly shutdown. It is the integration hub that turns command-line/environment state into the internal file, variable, rule, directory, job, and output subsystems used by the rest of make.

## Important APIs/Data Structures

- Global option flags include `just_print_flag`, `touch_flag`, `ignore_errors_flag`, `keep_going_flag`, `print_data_base_flag`, `question_flag`, `no_builtin_rules_flag`, `no_builtin_variables_flag`, `always_make_flag`, `check_symlink_flag`, `posix_pedantic`, `second_expansion`, `one_shell`, `not_parallel`, `output_sync`, and `verify_flag`.
- `struct stringlist` stores repeated option values such as `makefiles`, `directories`, `include_dirs`, `old_files`, `new_files`, `eval_strings`, `db_flags`, and `warn_flags`.
- `struct command_switch` is the command-line option table. It maps short/long options to storage, type, propagation rules, default/no-argument values, and origin tracking.
- `struct command_variable` tracks variables defined on the command line or through `MAKEFLAGS`, so `define_makeflags()` can serialize them into `MAKEOVERRIDES`.
- `goals` and `lastgoal` are `struct goaldep` chains built from non-option command arguments and later passed to `update_goal_chain()`.
- Public functions declared through `makeint.h` include `reset_makeflags()`, `define_makeflags()`, `should_print_dir()`, `temp_stdin_unlink()`, and `die()`.
- Job/output globals include `job_slots`, `jobserver_auth`, `max_load_average`, `make_sync`, `starting_directory`, `makelevel`, `default_goal_var`, `default_file`, and `cmd_prefix`.

## Control Flow

Startup begins in `main()`: initialize output formatting, install `close_stdout()` if stdout is usable, initialize `make_sync`, populate `stopchar_map`, set warning/i18n support, install fatal signal handlers, initialize normal stdout/stderr handling, derive `program`, initialize global hash tables, cache the temp directory, determine the current directory, define core special variables, configure `.FEATURES`, and import environment variables.

Option decoding happens in layers. `decode_env_switches()` parses `GNUMAKEFLAGS` and `MAKEFLAGS`, then `decode_switches()` parses the real command line. `init_switches()` builds `getopt_long()` data from `switches`; `handle_non_switch_argument()` classifies positional arguments as variable definitions, `.WAIT`, or goal targets; `decode_debug_flags()` and `decode_output_sync_flags()` translate parsed options into effective debug and output-sync state.

After option parsing, `main()` sets terminal variables, recursion level, `MAKE_COMMAND`, `MAKE`, command-variable metadata, stdin makefile temp files, child signal handling, suffixes, automatic variables, initial `MAKEFLAGS`, defaults, `.DEFAULT`, `.DEFAULT_GOAL`, and `--eval` content. It then calls `read_all_makefiles()`, decodes makefile-supplied `MAKEFLAGS`, disables builtins as needed, finalizes shell/platform choices, and configures the jobserver/output-sync relationship.

Before building real goals, the file snaps dependency and implicit-rule state, installs default rules, builds VPATH lists, applies `-o`/`-W`, initializes remote jobs, closes makefile-read output sync, and optionally remakes makefiles. Successful makefile remakes re-exec the process after cleaning intermediates, checking output/database flags, updating `MAKE_RESTARTS`, clearing output-sync state, and preparing jobserver descriptors for the exec.

Normal execution rebuilds `MAKEFLAGS`, enables final `-B` behavior, resolves `.DEFAULT_GOAL` when no goals were provided, shuffles goal prerequisites when requested, calls `update_goal_chain(goals)`, maps update status to make's exit code, emits final clock-skew warnings, and exits through `die()`.

Shutdown through `die()` is deliberately centralized: unlink stdin temp files, reap children, clean remote jobs, remove intermediates, print database/verify state, unload plugins, validate/clear jobserver tokens, close output contexts, clear output sync, return to the original directory, and exit.

## Dependencies

`main.c` includes `makeint.h` plus local subsystem headers `commands.h`, `debug.h`, `dep.h`, `filedef.h`, `getopt.h`, `job.h`, `os.h`, `rule.h`, `shuffle.h`, `variable.h`, and `warning.h`. It relies heavily on variable management, file/dependency databases, rule installation, read/remake logic, job execution, remote job hooks, output handling, warning policy, Guile/loadable modules, and OS jobserver/output-sync primitives. Conditional dependencies cover Windows, OS/2, DOS, VMS, z/OS, POSIX signals, stack limits, archives, symlink support, Guile, loadable modules, sanitizers, and maintainer mode.

## Integration Points

- `read_all_makefiles()`, `snap_deps()`, `install_default_suffix_rules()`, `convert_to_pattern()`, `install_default_implicit_rules()`, `snap_implicit_rules()`, and `build_vpath_lists()` connect startup parsing to the internal build graph.
- `update_goal_chain()` is used both for makefile remakes and final target updates.
- `define_variable*()`, `lookup_variable()`, `expand_variable()`, and `try_variable_definition()` bridge command/env inputs to the variable subsystem.
- `jobserver_setup()`, `jobserver_parse_auth()`, `jobserver_get_auth()`, `jobserver_pre_child()`, `jobserver_post_child()`, and `jobserver_acquire_all()` connect process orchestration to `posixos.c`/OS jobserver code.
- `output_init()`, `OUTPUT_SET()`, `OUTPUT_UNSET()`, `output_close()`, `osync_setup()`, and `osync_get_mutex()` connect option parsing and build phases to synchronized output.
- `remote_setup()`/`remote_cleanup()`, `guile_gmake_setup()`, `load_file()`, and `unload_all()` provide extension and remote execution hooks.

## Risks

- Global mutable state is extensive; option origins, makefile resets, restarts, and submake propagation can interact subtly.
- Jobserver setup/reset has correctness risk around inherited descriptors, invalid auth strings, token accounting, and re-exec.
- Output-sync state is reconfigured several times; stale `output_context`, mutex parsing failure, or sync disablement can produce confusing output behavior.
- Stdin makefile handling depends on temp-file lifecycle and re-exec argument rewriting.
- Signal handlers and cleanup paths call only selected safe operations in some contexts; changes near `temp_stdin_unlink()`, fatal signals, or child signal handling need care.
- Platform conditionals make behavior divergent on Windows, DOS, OS/2, VMS, z/OS, and POSIX hosts.

## Test/Build Signals

- Option parsing tests should cover command line, `MAKEFLAGS`, `GNUMAKEFLAGS`, repeated list options, optional arguments, command variables, `.WAIT`, and invalid values.
- Jobserver tests should cover top-level `-j`, submake auth, forced submake `-j`, `--jobserver-style`, invalid auth, and token cleanup on syntax/build failure.
- Output-sync tests should exercise `none`, `line`, `target`, and `recurse`, especially with parallel jobs and directory enter/leave logging.
- Restart tests should cover remade makefiles, `MAKE_RESTARTS`, stdin makefiles, `--temp-stdin`, and preservation of `-C`/`-f` semantics across exec.
- Build coverage must include feature-flag combinations such as `MAKE_JOBSERVER`, `NO_OUTPUT_SYNC`, `MAKE_SYMLINKS`, `MAKE_LOAD`, `HAVE_GUILE`, and the major OS branches.
