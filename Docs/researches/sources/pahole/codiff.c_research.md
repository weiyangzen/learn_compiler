# Research: sources/pahole/codiff.c

## Purpose
`codiff.c` implements the `codiff` command-line tool, which compares two object/debug-info files and reports changes in functions and struct layouts. It can emit detailed diffs, terse type-change summaries, quiet output, and aggregate function byte deltas.

## Important APIs/Data Structures
- CLI options: `--structs/-s`, `--functions/-f`, `--format_path/-F`, `--terse_type_changes/-t`, `--verbose/-V`, and `--quiet/-q`.
- Global `conf_load` sets `.get_addr_info = true` and receives format-path/cacheline settings.
- `struct diff_info` stores the matching tag/CU and signed size/prototype/layout difference for a changed item.
- Change flags `TCHANGEF__*` record terse struct differences in size, member count, type, offsets, bitfield data, padding, holes, and bit holes.
- `structs_printed` is a `strlist` used to avoid duplicate struct output across CUs.

## Control Flow
`main` parses options and two filenames, initializes dwarves, creates old/new `cus`, loads files unless a path is a character device, compares old CUs against matching new CUs, scans new CUs for added functions/structs, prints diffs, prints aggregate totals when needed, frees `priv` diff records, and exits. `cu_diff_iterator` pairs CUs by name and skips identical build IDs, then calls `diff_struct` and `diff_function`. `cu_find_new_tags_iterator` records added functions/structs from the new side. `cu_show_diffs_iterator` decides whether to print structs, functions, terse type output, or totals for each changed CU.

## Dependencies
The tool depends on argp, DWARF constants, standard C/POSIX headers, `dwarves.h` for CU/function/type traversal, and `dutil.h` for `strlist` helpers. It uses generic debug-format loading through `cus__load_file`, so it can compare whatever formats the configured loader path supports.

## Integration Points
`codiff` integrates with all debug loaders through `cus__load_file` and `conf_load.format_path`. It uses internal model APIs for finding functions/structs by name, computing prototypes, sizes, padding, and holes. It reuses `strlist` from `dutil.c` and version hooks from `dutil.h`.

## Risks
`cu_find_new_tags_iterator` and `cu_diff_iterator` can call lookup helpers with `old_cu`/`new_cu` that may be `NULL` if no matching CU exists, depending on external helper tolerance. Added/removed reporting is name-based and can miss semantic identity changes or confuse duplicate static symbols. Member pairing for anonymous members is order-sensitive. The default mode enables both function and struct diffs, which can be noisy on large files.

## Test/Build Signals
Build requires argp and the core dwarves libraries. Runtime signals include successful `cus__load_file` for both inputs, nonzero output for known differences, no output in quiet mode for identical inputs, correct terse flag names for targeted struct changes, and aggregate function totals when multiple CUs changed. Character-device inputs exercise the empty-side paths.
