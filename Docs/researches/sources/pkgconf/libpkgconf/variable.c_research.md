# Research: sources/pkgconf/libpkgconf/variable.c

## Purpose
`variable.c` implements the direct variable object API used by libpkgconf's bytecode-based variable substitution system.

## Important APIs/data structures
Exports are `pkgconf_variable_new`, `pkgconf_variable_free`, `pkgconf_variable_find`, `pkgconf_variable_get_or_create`, `pkgconf_variable_delete`, `pkgconf_variable_list_free`, `pkgconf_variable_eval`, and `pkgconf_variable_eval_str`. `pkgconf_variable_t` stores an embedded list node, key string, bytecode buffer/view, flags, and an `expanding` recursion guard field.

## Control flow
New variables allocate and duplicate keys. Lookup scans a `pkgconf_list_t` by key. Get-or-create reuses an existing node or allocates and appends a new one. Delete removes a node from its list and frees it. List free safely walks and deletes all nodes. Evaluation delegates to `pkgconf_bytecode_eval`; string evaluation builds a temporary buffer and freezes it to a caller-owned string.

## Dependencies
The module depends on bytecode evaluation, buffer finalization/freezing, intrusive list helpers, and standard allocation/string functions.

## Integration points
`tuple.c` compiles tuple assignments into variable bytecode using this API. `pkg.c`, `fragment.c`, `dependency.c`, and `license.c` indirectly evaluate variables while parsing package metadata.

## Risks
The `expanding` field is managed by bytecode evaluation rather than this file, so direct callers must not bypass evaluator invariants. `pkgconf_variable_list_free` does not call `pkgconf_list_zero`, leaving stale list head/tail if reused without reinitialization. Evaluation returns false for null inputs.

## Test/build signals
Tests should cover duplicate get-or-create behavior, deletion from head/tail/middle, list-free reuse expectations, evaluation of literal and variable bytecode, null argument handling, and ownership of strings returned by `pkgconf_variable_eval_str`.
