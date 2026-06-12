# Research: sources/make/src/variable.c

## Purpose

`variable.c` implements GNU Make's variable database: pattern-specific variables, global and per-file variable sets, assignment parsing, assignment semantics, export-to-environment construction, automatic variable initialization, special variables, and variable database printing.

## Important APIs and Data Structures

- Global state includes `env_recursion`, `current_variable_set_list`, the static `global_variable_set`, `global_setlist`, `pattern_vars`, `last_pattern_vars[]`, and `variable_changenum`.
- Pattern-specific APIs are `create_pattern_var()` and the internal `lookup_pattern_var()`.
- Variable table APIs are `init_hash_global_variable_set()`, `define_variable_in_set()`, `undefine_variable_in_set()`, `lookup_variable()`, `lookup_variable_for_file()`, and `lookup_variable_in_set()`.
- Scope and context APIs are `initialize_file_variables()`, `create_new_variable_set()`, `push_new_variable_scope()`, `pop_variable_scope()`, `install_file_context()`, `restore_file_context()`, and `merge_variable_set_lists()`.
- Assignment APIs are `do_variable_definition()`, `parse_variable_definition()`, `assign_variable_definition()`, and `try_variable_definition()`.
- Export and diagnostics APIs are `target_environment()`, `warn_undefined()`, `reset_env_override()`, `print_variable_data_base()`, `print_file_variables()`, `print_target_variables()`, and Windows-only `sync_Path_environment()`.

## Control Flow

Variable definitions enter through `try_variable_definition()` or `do_variable_definition()`. `parse_variable_definition()` identifies assignment operators (`=`, `:=`, `::=`, `:::=`, `+=`, `!=`, `?=`), expands computed variable names, and delegates semantic handling to `do_variable_definition()`. That function computes the stored value based on flavor: simple assignments expand immediately, recursive assignments store verbatim text, POSIX `:::=` expands then escapes dollars, shell assignments call `func_shell_base()`, and appends merge against visible or local prior definitions.

Lookups walk `current_variable_set_list` from most-specific to least-specific, respecting `private_var` inheritance barriers through parent target lists. File initialization connects a target's variable set to parent, double-colon, global, and pattern-specific sets; pattern variables are materialized after parsing so later pattern definitions can apply.

`target_environment()` builds a temporary hash of visible exportable variables, expands recursive values where required, increments `MAKELEVEL`, invalidates jobserver auth in non-recursive children when needed, converts `PATH` on Windows, and returns a null-terminated `name=value` vector.

## Dependencies

The file depends on `variable.h`, `hash.h`, `filedef.h`, `commands.h`, `dep.h`, `job.h`, `os.h`, `rule.h`, `warning.h`, and Windows `pathstuff.h` when enabled. It calls into expansion, function, shell, warning, file, directory, jobserver, and platform-specific shell-location code declared elsewhere in the make source tree.

## Integration Points

This module is central to parsing makefiles, expanding variables, target-specific and pattern-specific variable behavior, recursive make environment setup, `$(shell ...)`, `.VARIABLES`, `.RECIPEPREFIX`, `.WARNINGS`, `MAKEFLAGS`, `MAKELEVEL`, `SHELL`, `VPATH`, and `GPATH`. VMS integration lazily imports DCL symbols/logicals through `getenv()`. Windows integration locates `SHELL`, canonicalizes `PATH`, and synchronizes the process environment.

## Risks

Origin precedence is subtle; changes can allow environment, command-line, override, or automatic variables to incorrectly replace stronger definitions. Recursive expansion and `env_recursion` guard environment generation from loops, so export changes can introduce recursion or stale values. Pattern-variable ordering is intentionally shortest-first but searched to honor longest-stem semantics. `variable_changenum` drives `.VARIABLES`; missing increments can make introspection stale. Platform-specific `SHELL`, `PATH`, and VMS getenv handling can diverge from POSIX behavior.

## Test and Build Signals

Useful signals include successful GNU Make builds across POSIX, Windows, DOS/OS2, and VMS configurations; variable assignment tests for all operators; target-specific and pattern-specific variable tests; export and recursive make tests covering `MAKELEVEL`, `MAKEFLAGS`, and jobserver invalidation; `.VARIABLES`, `.RECIPEPREFIX`, `.WARNINGS`, and undefined-variable warning tests; and Windows/VMS platform runs for `SHELL`, `PATH`, and DCL symbol behavior.
