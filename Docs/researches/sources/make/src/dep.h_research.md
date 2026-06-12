# Research: sources/make/src/dep.h

## Purpose

`dep.h` defines GNU Make's dependency-chain data structures and filename-list parsing interface. It is the shared representation for parsed prerequisites, goal targets, name sequences produced by globbing, and makefile-reading goals.

## Important APIs/Data Structures

- `NAMESEQ(_t)` defines the common `next` and `name` fields for filename chains.
- `struct nameseq` is a simple chain of names, typically from parsing or globbing.
- `DEP(_t)` extends `NAMESEQ` with `struct file *file`, shuffle linkage, stem, flags, and dependency state bits.
- `struct dep` represents one prerequisite in a target's dependency chain.
- `struct goaldep` extends dependency fields with makefile read/update error state and source location.
- `RM_*` flags describe makefile-reading behavior.
- `PARSEFS_*` flags control filename sequence parsing: stripping, archive handling, globbing, existence filtering, caching, one-word parsing, and `.WAIT`.
- `PARSE_FILE_SEQ` and `PARSE_SIMPLE_SEQ` wrap `parse_file_seq`.
- Allocation/free helpers create and release `nameseq`, `dep`, and `goaldep` chains.
- `dep_name(d)` resolves either `d->name` or `d->file->name`.

## Control Flow

The header has no executable algorithm aside from inline allocation/free helpers under maintainer-mode conditions. It defines how dependency parsing proceeds: callers pass a mutable string pointer, element size, stop map, optional prefix, and parse flags to `parse_file_seq`; the result is cast to the requested sequence type. Later code may replace a dependency's textual `name` with a `file` pointer after entering it into the file database.

## Dependencies

The header references `struct file`, `floc`, and `enum update_status`, which come from broader make internals. It depends on allocator helpers such as `xcalloc` and standard `free` being available to includers. Archive globbing is declared when archive support is enabled.

## Integration Points

`file.c` uses `split_prereqs`, `enter_prereqs`, and `dep_name` to parse and normalize prerequisite chains. `commands.c` uses dependency chains to compute automatic variables. `dir.c` and `function.c` use `PARSE_FILE_SEQ` for glob/file-list expansion. Makefile reading returns `struct goaldep` chains, and goal updating consumes them through `update_goal_chain`.

## Risks

The macro-based inheritance pattern means `struct dep`, `struct goaldep`, and `struct nameseq` can be cast for shared free routines; field order must remain compatible. The `name`/`file` dual representation requires callers to use `dep_name` unless they know the dependency has not been entered. Bitfields encode important semantics such as order-only prerequisites, second expansion, static patterns, ignored automatic variables, and `.WAIT`; dropping or mis-copying a bit changes build behavior.

## Test/Build Signals

Useful signals include prerequisite parsing tests, archive prerequisite tests, glob expansion tests, order-only prerequisite behavior, second expansion, static pattern rules, `.WAIT`, makefile include handling, and update-goal-chain behavior. Maintainer builds should also compile inline helper variants.
