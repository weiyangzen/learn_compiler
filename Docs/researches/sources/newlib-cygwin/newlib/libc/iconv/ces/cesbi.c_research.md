# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/cesbi.c

## Purpose

`cesbi.c` is generated registry data for built-in CES converters. It maps enabled encoding names to the converter handler tables that implement conversions to UCS and from UCS.

## Important APIs and Data Structures

- Per-converter name arrays such as `iconv_ces_names_table[]`, `iconv_ces_names_euc[]`, and `iconv_ces_names_ucs_2[]` list enabled encoding strings.
- `_iconv_to_ucs_ces[]` is the exported registry for input encodings converted to UCS.
- `_iconv_from_ucs_ces[]` is the exported registry for UCS converted to output encodings.
- Handler symbols include `_iconv_to_ucs_ces_handlers_table`, `_iconv_from_ucs_ces_handlers_euc`, and other converter-specific handler tables declared by `cesbi.h`.

## Control Flow

Preprocessor macros decide which name arrays and registry entries are emitted. Each array includes only encoding names whose `_ICONV_FROM_ENCODING_*` or `_ICONV_TO_ENCODING_*` macros are enabled. The final registries are NULL-terminated, allowing iconv core code to scan until it finds a matching encoding name and handler set.

## Dependencies

The file includes `_ansi.h`, `newlib.h`, `../lib/ucsconv.h`, and `cesbi.h`. It depends on generated encoding-name macros from `encnames.h` and on handler definitions in converter implementation files.

## Integration Points

Iconv open/setup code uses these registries to select a CES converter for a requested encoding. The file ties generated build-time encoding selections to concrete converter implementations such as `table.c`, `euc.c`, `ucs-2.c`, and UTF/ASCII converters outside this work item.

## Risks

Because this file is generated, manual edits can desynchronize encoding names, handler declarations, and dependency macros. If an encoding macro enables a registry entry without compiling the corresponding converter source, link errors result. If aliases are resolved elsewhere to names absent here, iconv open will fail for that encoding.

## Test and Build Signals

Build success with multiple enabled encodings is the primary signal. Runtime tests should verify that opening each enabled encoding locates the expected to-UCS and from-UCS handler and that disabled encodings are not present in the registry.
