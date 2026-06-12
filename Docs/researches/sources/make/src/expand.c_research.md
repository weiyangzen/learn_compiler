# Research: sources/make/src/expand.c

## Purpose

`expand.c` implements core variable and string expansion for GNU Make. It owns the shared variable-output buffer, expands simple and recursive variables, parses `$` references, dispatches built-in functions through `handle_function`, implements substitution references, and supports target-specific expansion contexts.

## Important APIs/Data Structures

- `char *variable_buffer` and `variable_buffer_length` hold the active expansion output.
- `variable_buffer_output(char *ptr, const char *string, size_t length)` appends to the shared buffer with growth and NUL termination.
- `initialize_variable_output`, `install_variable_buffer`, `restore_variable_buffer`, and `swap_variable_buffer` manage expansion-buffer contexts.
- `recursively_expand_for_file(struct variable *v, struct file *file)` expands recursive variables with recursion checks and optional file context.
- `expand_variable_output`, `expand_variable_buf`, `allocated_expand_variable`, and `allocated_expand_variable_for_file` expand variable references.
- `expand_string_buf`, `expand_string_for_file`, and `allocated_expand_string_for_file` expand whole strings.
- `expand_argument` expands function arguments without clobbering the caller's active expansion.
- Internal `variable_append` and `allocated_variable_append` construct `+=` values across variable-set lists.

## Control Flow

Expansion writes into `variable_buffer`. Whole-string expansion copies the input first, because `$(eval ...)` or variable redefinition can free or alter the original while expansion is in progress. The scanner copies ordinary text until `$`, then handles `$$`, trailing `$`, parenthesized/braced variable references, built-in function calls, substitution references like `$(VAR:A=B)`, and one-character variable references.

Recursive variable expansion installs source-location context for diagnostics, detects infinite recursion through `v->expanding` and `exp_count`, optionally installs a target-specific variable context, handles append semantics and override precedence, then expands or copies the variable value. Allocated expansion functions temporarily replace the global buffer, perform expansion, then return the produced buffer while restoring the old one.

## Dependencies

This file depends on `commands.h`, `debug.h`, `filedef.h`, `job.h`, `rule.h`, `variable.h`, and `warning.h`. It calls function-dispatch APIs implemented in `function.c`, pattern-substitution helpers, variable lookup/definition context APIs, target-specific variable context installation, and undefined-variable warning logic.

## Integration Points

Almost all makefile semantics flow through this module: recipe expansion, prerequisite second expansion in `file.c`, built-in function argument handling in `function.c`, target-specific variable expansion, and recursive variable evaluation. `commands.c` creates automatic variables that this file later expands. `function.c` relies on `expand_argument` and the shared buffer discipline to safely implement nested functions.

## Risks

The global buffer is efficient but fragile: nested expansion must install and restore buffers correctly or corrupt caller output. Returned non-allocated expansion pointers are invalidated by later expansions. Recursion detection must balance backward compatibility for exported environment variables with true self-reference errors. Substitution-reference parsing with nested `$`, parentheses, and braces is easy to regress. Append and override rules for target-specific variables are subtle and depend on variable-set ordering.

## Test/Build Signals

Relevant tests include recursive variables, simple variables, `+=`, override and command-line precedence, target-specific and pattern-specific variables, automatic variables in recipes, nested function calls, substitution references, undefined-variable warnings, `$(eval ...)` during expansion, and recursion diagnostics. Memory-checking tests should stress nested allocated and non-allocated expansions.
