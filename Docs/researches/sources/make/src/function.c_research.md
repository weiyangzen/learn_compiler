# Research: sources/make/src/function.c

## Purpose

`function.c` implements GNU Make's built-in expansion functions and the dispatcher that recognizes `$(function ...)` and `${function ...}` calls. It covers text substitution, word/list operations, path operations, conditionals, variable introspection, user-defined calls, shell execution, makefile evaluation, file I/O, wildcard expansion, and loadable-plugin function registration.

## Important APIs/Data Structures

- `struct function_table_entry` describes a function name, arity, expansion policy, implementation pointer, allocation mode, and whether it may add commands.
- `function_table` is a hash table initialized by `hash_init_function_table`.
- `subst_expand`, `patsubst_expand_pat`, `patsubst_expand`, and `pattern_matches` are reusable text/pattern helpers.
- `handle_function(char **op, const char **stringp)` detects, parses, expands arguments for, and invokes built-in functions.
- `func_call` implements user-defined function invocation with `$0`, `$1`, etc.
- `func_shell_base` and `func_shell` run shell commands and fold output into expansion text.
- `func_eval` parses expanded makefile text.
- `func_file` reads, writes, or appends files during expansion.
- `define_new_function` registers dynamically loaded functions.

## Control Flow

Expansion code in `expand.c` calls `handle_function` after seeing a parenthesized or braced reference. This file looks up the function name, finds the matching close delimiter while counting nested delimiters and commas, splits arguments, optionally expands them, validates arity, and invokes the implementation. Functions with short-circuit semantics (`if`, `or`, `and`, `intcmp`, `foreach`, `let`) receive unexpanded arguments and expand only selected pieces.

Text functions operate directly on the shared `variable_buffer`. `call` first checks whether the target name is itself a built-in function; otherwise it looks up a make variable and expands it in a temporary variable scope with numbered arguments. `shell` constructs a child command, captures stdout through a pipe, waits through the job reaper, folds newlines, and updates `.SHELLSTATUS`. `eval` temporarily swaps the expansion buffer so parsing can run safely.

## Dependencies

This file depends on `commands.h`, `debug.h`, `dep.h`, `filedef.h`, `job.h`, `os.h`, and `variable.h`. It uses the shared expansion buffer from `expand.c`, dependency parsing for wildcard globbing, directory/glob hooks, child execution and environment construction, variable scopes, makefile evaluation, output synchronization, and platform-specific pipe/process code.

## Integration Points

The dispatcher is called from `expand_string_buf` in `expand.c`. Wildcard and file functions interact with `dir.c` and `command_count`; `$(file >...)` increments `command_count` so directory caches become stale. `$(eval ...)` feeds parsed makefile text back into the reader, affecting `file.c` and variables. `$(shell ...)` integrates with job reaping and target environments. Loadable objects can extend this function table through `define_new_function`.

## Risks

Argument parsing must preserve nested references and only split at top-level commas. Short-circuit functions must not expand inactive branches, because inactive branches may contain errors or side effects. `$(shell ...)` is process- and platform-sensitive and must avoid deadlocks while cooperating with output sync and child reaping. `$(file ...)` performs filesystem side effects during expansion and must keep directory caches coherent. Dynamic functions are assumed to have side effects and increment `command_count`, which may be conservative but protects cache correctness.

## Test/Build Signals

Relevant tests include every built-in function, nested function parsing, arity errors, substitution and pattern substitution, wildcard expansion, `foreach`, `let`, `call`, conditionals, integer comparison, `eval`, `value`, `origin`, `flavor`, `shell` output and `.SHELLSTATUS`, `file` read/write/append, path normalization, dynamic function loading, and platform-specific shell/pipe behavior.
