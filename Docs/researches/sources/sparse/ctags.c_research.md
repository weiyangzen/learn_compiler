# Research: sources/sparse/ctags.c

## Purpose

`ctags.c` is a command-line tool that generates a `tags` file from Sparse preprocessing/parsing results. It walks Sparse symbol scopes and emits ctags-compatible records for functions, variables, types, members, labels, macros, and undef entries.

## Important APIs/Data Structures

- `main()` initializes Sparse, parses files, scans scopes, sorts tags, and writes `tags`.
- `taglist` accumulates symbols selected for tag output.
- `cmp_sym()` sorts symbols by identifier, stream name, and line.
- `examine_symbol()` follows symbol type chains and assigns tag kinds.
- `examine_namespace()` maps namespaces to tag kinds and dispatches symbol examination.

## Control Flow

The tool examines symbols from `sparse_initialize()`, parses each file with `sparse(file)`, examines `file_scope->symbols`, then examines `global_scope->symbols`. Symbols are marked `visited` to avoid duplicate traversal. After scanning, `sort_list()` orders `taglist`, and `show_tags()` writes a ctags header plus one line per unique identifier/file/line combination.

## Dependencies

The file includes standard I/O/string/process headers and Sparse `parse.h` and `scope.h`. It depends on global `file_scope` and `global_scope`, symbol namespaces and types, `stream_name()`, `show_ident()`, ptr-list iteration, and Sparse initialization/parsing.

## Integration Points

The tool consumes the same front-end symbol tables as other Sparse clients. It sets `sym->kind` directly to ctags kind characters such as `f`, `v`, `s`, `u`, `e`, `m`, `l`, `d`, and `t`.

## Risks

The code mutates `sym->visited` and `sym->kind`, so it is best used as a standalone process. Unknown symbol types or namespaces call `die()`. The generated file is always named `tags` in the current directory, and failed open only prints `perror()` before returning from `show_tags()`.

## Test/Build Signals

Smoke tests should run the tool on files with variables, functions, structs/unions/enums, typedefs, macros, labels, and duplicate declarations. Signals include a created `tags` file, valid ctags header lines, expected kind letters, sorted output, and no duplicate same-file same-line entries.
