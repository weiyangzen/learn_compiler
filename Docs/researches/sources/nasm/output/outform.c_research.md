# Research: sources/nasm/output/outform.c

## Purpose

`outform.c` manages NASM output-format discovery and listing. It builds the compiled-in driver table by including `outform.h` with `BUILD_DRIVERS_ARRAY`, resolves user format names and aliases, resolves debug-format names for a selected output format, and prints output/debug format lists.

## Important APIs and Data Structures

The public functions are `ofmt_find`, `dfmt_find`, `ofmt_list`, and `dfmt_list`.

`drivers` is a null-terminated array of `const struct ofmt *` generated in `outform.h` from `OF_*` preprocessor configuration. `ofmt_aliases` maps alias short names such as `elf`, `macho`, `omf`, `omf2`, `os2`, and `win` to concrete output formats when those formats are compiled in.

`struct ofmt_alias` is used by `ofmt_find` to report that a lookup was satisfied by an alias rather than a primary output-format short name.

## Control Flow

`ofmt_find` clears the alias output pointer, scans primary drivers first with case-insensitive matching against `of->shortname`, then scans aliases. When an alias matches, it returns the target `ofmt` and sets `*ofmt_alias`; otherwise it returns `NULL`.

`dfmt_find` scans the selected output format's null-terminated `debug_formats` array for a case-insensitive short-name match and returns the matching debug format or `NULL`.

`ofmt_list` prints all primary drivers with descriptions and a default marker, then prints aliases as alias records. `dfmt_list` scans all compiled-in output formats and prints non-null debug formats with an output-format prefix on the first line of each group and default markers where applicable.

## Dependencies

The file depends on `outform.h` for driver declarations and generated arrays, `outlib.h` for `null_debug_arr` and `null_debug_form`, and NASM string/array helpers such as `nasm_stricmp` and `ARRAY_SIZE`. It writes listings to caller-provided `FILE *` streams.

## Integration Points

NASM front-end option handling uses `ofmt_find` to resolve `-f` output names and detect aliases. Debug option handling uses `dfmt_find` after an output format has been selected. Help/version commands use `ofmt_list` and `dfmt_list` to present compiled-in capabilities.

Because the driver array is generated from `outform.h`, build-time `OF_*` choices directly determine what these functions can find and list.

## Risks

Primary driver names intentionally take precedence over aliases, so adding a new format short name can shadow an alias. Alias lists must stay consistent with driver availability guards. `dfmt_list` suppresses `null_debug_form`, so debug-list output depends on correct null debug array usage by each backend. The default marker depends on pointer identity with the selected default format.

## Test and Build Signals

Tests should compile representative format subsets and verify lookup success, alias reporting, case-insensitive matching, unknown-name failure, debug-format lookup, output list contents, alias list contents, and default markers. Build signals include successful compilation with minimal `OF_ONLY` configurations and full `OF_ALL` configurations.
