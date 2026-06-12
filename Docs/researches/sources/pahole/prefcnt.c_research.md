# Research: sources/pahole/prefcnt.c

## Purpose
`prefcnt.c` implements a reference-count style diagnostic that marks debug tags reachable from functions and then prints declared-file tags that were not visited. It helps identify type information present in a CU but not referenced through function signatures, locals, inlined subroutines, or class members.

## Important APIs/Data Structures
The program uses the common `struct conf_fprintf` and `struct conf_load` configuration objects. It operates directly on dwarves `struct tag`, `struct class_member`, `struct parameter`, `struct variable`, `struct inline_expansion`, `struct lexblock`, and `struct function` objects, using their embedded `visited` flags.

## Control Flow
`main()` initializes dwarves, loads files from `argv + 1`, runs `cu_refcnt_iterator()` over all CUs, then runs `cu_lost_iterator()` over all tags. `refcnt_function()` marks the function prototype, return type, parameters, and lexical-block contents. `refcnt_tag()` marks a tag and recurses into struct/union members through `refcnt_member()`. `lost_iterator()` prints any unvisited tag that has declaration-file information.

## Dependencies
The file depends on `dwarf.h` constants, standard C headers, `dwarves.h`, and `dutil.h`. It relies on `cu__type()`, `cu__function()`, `cu__for_each_function()`, `cu__for_all_tags()`, `tag__fprintf()`, and linked-list iteration over lexical blocks and function parameters.

## Integration Points
`prefcnt` is one of the dwarves suite binaries listed in the RPM spec. It uses the same `cus__load_files()` path as other tools, so any loader format supported by `conf_load` can feed the analysis, although this file exposes no argp options for selecting a format.

## Risks
The logic mutates shared `visited` fields in the loaded tag graph, so it assumes the CU is not concurrently inspected by unrelated logic. It only follows struct/union members from referenced tags; enums, typedef chains, pointer targets, and modifiers are handled only insofar as `cu__type()` references lead to tags processed by the visited recursion. No explicit cleanup occurs before process exit on load failure.

## Test/Build Signals
A basic runtime signal is `prefcnt FILE`, expecting a list of unvisited declared tags or no output. Build signals are successful access to the `visited` fields and tag-kind helpers in the dwarves model.
