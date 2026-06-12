# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/Makefile.inc

## Purpose

`Makefile.inc` adds CES converter sources to the Newlib libc build when iconv support is enabled. It is the build-system entry point for the converter implementations in `newlib/libc/iconv/ces`.

## Important APIs and Data Structures

- The key build variable is `libc_a_SOURCES`, extended with CES source paths.
- The conditional gates are `ENABLE_NEWLIB_ICONV` and `!ELIX_LEVEL_1`.
- Listed sources include UTF, UCS, ASCII, table, table-PCS, EUC, and registry files.

## Control Flow

If `ENABLE_NEWLIB_ICONV` is false, this fragment contributes no sources. If iconv is enabled but the build targets EL/IX level 1, the listed interfaces are also omitted. Otherwise the CES converter C files are appended to the libc archive source list.

## Dependencies

The file depends on the surrounding Automake-style make fragment context that defines `%D%`, `libc_a_SOURCES`, `ENABLE_NEWLIB_ICONV`, and `ELIX_LEVEL_1`.

## Integration Points

This fragment integrates the CES implementation files with the larger Newlib libc archive. The sources it lists define handler tables consumed by iconv core code and by generated metadata in `cesbi.c` and `cesbi.h`.

## Risks

The source list must stay synchronized with generated headers and encoding dependency logic. Omitting a converter source while leaving its handler declarations enabled would produce link failures. Including these sources at EL/IX level 1 would violate the intended interface-level gating.

## Test and Build Signals

Build signals are the presence of the CES object files in iconv-enabled, non-EL/IX-level-1 builds and their absence when either condition disables them. Link success with representative encodings confirms that handler declarations and source inclusion match.
