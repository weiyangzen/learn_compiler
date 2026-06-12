# Research: sources/make/src/variable.h

## Purpose

`variable.h` declares GNU Make's variable model and public variable-related APIs. It is the shared contract between the parser, expander, evaluator, file/target logic, function implementation, and environment construction code.

## Important APIs and Data Structures

- `enum variable_origin` encodes precedence from `o_default` through `o_automatic`.
- `enum variable_flavor` distinguishes recursive, simple, POSIX expanded-recursive, append, shell, and append-value assignments.
- `enum variable_export` controls default export decisions, forced export, forced no-export, and export-if-set behavior.
- `enum variable_scope` separates global, target-specific, and pattern-specific definition contexts.
- `struct variable` stores name, value, definition location, length, expansion/export flags, private/per-target markers, flavor, origin, and export policy.
- `struct variable_set`, `struct variable_set_list`, and `struct pattern_var` define hash-backed variable scopes and pattern-specific variable records.
- Declared APIs cover expansion entry points, variable definition/lookup, scope push/pop, file context install/restore, environment creation, pattern variable creation, warning hooks, and function registration.

## Control Flow

Consumers include this header to interpret or manipulate variable state without owning hash internals. Parser code fills a temporary `struct variable`, then calls definition APIs. Expansion code uses lookup APIs and recursive expansion declarations. Target/file code uses file-context APIs to switch the active scope chain. Command execution uses `target_environment()` to convert visible variables into a child environment.

## Dependencies

The header depends on `hash.h`, the `floc` type and utility macros from included make internals, and forward-declared `struct file`. Function registration uses `gmk_func_ptr`, and expansion declarations link to `expand.c` and `function.c`.

## Integration Points

`variable.h` is the main boundary between `variable.c`, `expand.c`, `function.c`, `read.c`, `file.c`, `job.c`, and platform support. Macros such as `define_variable_cname()`, `define_variable_global()`, and `define_variable_for_file()` encode common scope choices used throughout make.

## Risks

The bitfield layout in `struct variable` is size-sensitive; adding flags can affect ABI assumptions inside the program and memory use for large variable tables. Origin enum ordering is semantic, not cosmetic, because integer comparison enforces override precedence. Macro wrappers hide the current variable scope, so misuse can define variables in the wrong set. `EXP_COUNT_BITS` bounds self-referential expansion handling.

## Test and Build Signals

Build signals are broad because most make sources include this contract. Tests should cover all assignment flavors, variable origin precedence, export flags, file and pattern scopes, self-reference expansion limits, and plugin/function registration if enabled.
