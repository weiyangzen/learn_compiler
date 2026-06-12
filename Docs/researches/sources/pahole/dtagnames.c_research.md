# Research: sources/pahole/dtagnames.c

## Purpose
`dtagnames.c` implements a small diagnostic tool that loads debug-info files and prints the DWARF tag name for every tag in every loaded compilation unit.

## Important APIs/Data Structures
- Static `conf_fprintf conf` and `conf_load` with `.conf_fprintf = &conf`.
- `class__tag_name` prints `dwarf_tag_name(tag->tag)` for each visited tag.
- `cu__dump_class_tag_names` calls `cu__for_all_tags`.
- `cus__dump_class_tag_names` iterates all CUs with `cus__for_each_cu`.
- `main` initializes dwarves, loads files from `argv + 1`, prints tags, and cleans up.

## Control Flow
The program creates a `cus`, initializes dwarves, resolves cacheline size, loads all command-line files through `cus__load_files`, reports load errors if any, then walks every CU and every tag to print the tag name. Cleanup deletes the CU set and exits the dwarves subsystem.

## Dependencies
It depends on `dwarves.h` for loading/traversal APIs and tag names, `dutil.h` for common initialization/version-related utilities used indirectly, and standard I/O/stdlib.

## Integration Points
This tool exercises the generic debug-format loader stack and the core tag traversal API. It can be used as a simple smoke test for loaders such as DWARF, CTF, or BTF when those formats are available through `cus__load_files`.

## Risks
The argument parsing is minimal; no files means it still calls the loader with `argv + 1`, relying on external behavior. Output is raw and can be very large. The callback name `class__tag_name` is broader than its behavior because it prints all tag names, not just class tags.

## Test/Build Signals
Build requires the core dwarves library. Runtime success is indicated by a zero exit code and one tag-name line per loaded tag. Load failures are reported through `cus__fprintf_load_files_err`.
