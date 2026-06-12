# Research: sources/pahole/pdwtags.c

## Purpose
`pdwtags.c` implements the `pdwtags` command, a debugging-information dumper that walks each loaded compilation unit and prints raw-ish DWARF/dwarves tags grouped as types, functions, variables, constants, and top-level namespaces. It is a diagnostic front end over the dwarves type model rather than a transformer.

## Important APIs/Data Structures
The file centers on `struct conf_fprintf conf` and `struct conf_load pdwtags_conf_load`. `emit_tag()` dispatches by tag kind, using `tag__is_struct()`, `class__find_holes()`, `base_type__name()`, `tag__is_pointer()`, `tag__fprintf()`, and `tag__size()`. `cu__emit_tags()` uses CU iteration macros such as `cu__for_each_type`, `cu__for_each_function`, `cu__for_each_variable`, `cu__for_each_constant`, and `cu__for_each_namespace`.

## Control Flow
`main()` initializes dwarves state, resolves cacheline size, parses `-F/--format_path` and `-V/--verbose`, then calls `cus__load_files()`. Loading invokes `pdwtags_stealer()` for each CU, which immediately calls `cu__emit_tags()` and returns `LSK__DELETE`, so CU memory is discarded after output. Function printing temporarily sets `conf.no_semicolon` while it emits prototypes and lexical blocks.

## Dependencies
The source depends on `argp`, standard I/O/allocation headers, and the dwarves public utility headers `dwarves.h` and `dutil.h`. It relies on DWARF tag constants and the shared formatter/load infrastructure supplied by the dwarves library.

## Integration Points
This command integrates with the shared `cus__load_files()` loader and argp version hook `dwarves_print_version`. The `-F` option controls which debug format loader is tried, making the command usable for DWARF/BTF-style inputs supported by the common loader.

## Risks
Output is intentionally broad and mostly unfiltered, so very large binaries can produce huge output. It calls `class__find_holes()` for structs before printing, so formatting may mutate cached analysis fields. Pointer tags are printed specially as raw target type IDs, which is useful for diagnostics but less stable for user-facing comparisons.

## Test/Build Signals
Build health is indicated by successful linkage against the dwarves loader and formatter APIs. Runtime smoke signals are `pdwtags -F dwarf FILE` or `pdwtags -F btf FILE`, plus `-V` for declaration info. The RPM spec in this work item packages `pdwtags` as a shipped binary.
