# Research: sources/sparse/semind.c

## Purpose
`semind.c` implements `semind`, a Sparse-backed semantic indexer for C. It has three subcommands: `add` parses files and records symbol uses/definitions into SQLite, `rm` deletes indexed files by glob, and `search` queries the index by symbol, kind, mode, path, or source location.

## Important APIs/Data Structures
The command table maps command names to database flags, option parsers, and handlers. `struct index_record` is the SQLite insertion payload for file id, position, symbol, kind, mode, and context. `struct semind_streams` maps Sparse input stream ids to database file ids. Prepared statements cover locking, file selection/insertion/deletion, and record insertion. The reporter callbacks `r_symdef`, `r_symbol`, `r_memdef`, and `r_member` adapt `dissect()` events into database rows.

## Control Flow
`main()` resolves `cwd`, parses global options, selects the command, parses command options, opens the database, and invokes the handler. `command_add()` creates an in-memory temp table, prepares statements, runs `dissect()`, then bulk inserts temp rows into the persistent `semind` table. `update_stream()` lazily maps new Sparse streams to project-relative file records and refreshes stale file rows by mtime. `command_search()` dynamically builds a SQL query and streams rows through `search_query_callback()`, which expands format escapes.

## Dependencies
The file depends on libc/POSIX path and file APIs, `getopt_long`, SQLite3, and Sparse's `dissect.h` callbacks plus global input stream state.

## Integration Points
It integrates with Sparse by forcing `tabstop = 1`, calling `sparse_initialize()`, setting `dissect_show_all_symbols`, and passing reporter callbacks to `dissect()`. It uses `SINDEX_DATABASE` and `SINDEX_BASEDIR` as environment overrides.

## Risks
Search SQL is assembled with `sqlite3_str` and `%Q`, but option parsing mutates the location argument in place. The code assumes source files remain readable for `%s` output. `print_file_line()` increments `semind_file_lnum` before each `getline()`, so off-by-one behavior should be watched. `r_member()` uses a fixed 1024 byte buffer for composed member names.

## Test/Build Signals
Build requires SQLite development headers and linking against SQLite. Useful checks are `semind add` on a small project, mtime refresh behavior, `rm` glob deletion, and `search` output formats including `%m`, `%k`, and `%s`.
