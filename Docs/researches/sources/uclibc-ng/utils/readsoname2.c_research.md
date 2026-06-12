# Research: sources/uclibc-ng/utils/readsoname2.c

## Purpose
`readsoname2.c` defines `readsonameXX`, a static ELF dynamic-section reader used to discover a shared object's `DT_SONAME` and infer the libc family from `DT_NEEDED` entries. The `XX`/`ElfW` style indicates it is intended to be included or macro-expanded for a concrete ELF class.

## Important APIs/Data Structures
- `readsonameXX(char *name, FILE *infile, int expected_type, int *type)` maps an ELF file, scans program headers and dynamic entries, returns a duplicated SONAME string when found, and writes the inferred library type through `type`.
- ELF structures used through `ElfW(...): Ehdr`, `Phdr`, `Dyn`, `Addr`.
- Dynamic tags inspected: `DT_STRTAB`, `DT_SONAME`, `DT_NEEDED`, `and DT_NULL`.
- External context expected by the snippet includes `LIB_DLL`, `LIB_ANY`, `LIB_ELF`, `needed_tab`, `byteswap`, `warn`, `xstrdup`, and byte-swap helpers.

## Control Flow
The function rejects an expected DLL type by warning and relaxing the expected type to `LIB_ANY`. It initializes the output type to `LIB_ELF`, mmaps the file privately with write permission, validates that the ELF header and program-header table fit within the file mapping, and determines whether fields need byte swapping from `e_ident[EI_DATA]` and `UCLIBC_ENDIAN_HOST`.

It then scans program headers to compute the first load address and locate `PT_DYNAMIC`. The dynamic array is bounds-checked, the string table virtual address is discovered from `DT_STRTAB`, and a second dynamic scan processes `DT_SONAME` and `DT_NEEDED` strings. Matching `needed_tab` entries update the inferred libc type and conflicting matches set a `multi_libcs` warning. The function applies `expected_type` as a fallback if no libc-specific dependency was found, warns on mismatches, unmaps the file, and returns the SONAME or `NULL`.

## Dependencies
This file depends on the portability and ELF support normally provided by surrounding utility code: `mmap`, `munmap`, `fstat`, `fileno`, `getpagesize`, ELF constants, byte-order macros, and libc classification tables. It also depends on mutable private mappings because it byte-swaps fields in place.

## Integration Points
The function integrates with uClibc-ng library scanning tools, likely as part of an `ldconfig`-style utility. Its output feeds SONAME cache entries and libc-type filtering for directories that are expected to contain a specific ABI/libc family.

## Risks
- The string pointer bounds check uses combined virtual/file offsets and is easy to get wrong; malformed ELF files could still produce out-of-range `needed` pointers before `strcmp` or `xstrdup`.
- Only a subset of fields is byte-swapped, and the code mutates the mapped copy; adding field uses requires explicit byte-swap updates.
- `PT_DYNAMIC` is compared as numeric `2` instead of `PT_DYNAMIC`, which obscures intent and can hide mistakes.
- `mmap` requests `PROT_READ | PROT_WRITE` even though the file is only read; this depends on `MAP_PRIVATE` and may fail under stricter mappings.

## Test/Build Signals
Build coverage comes from compiling the utility variant that includes this file for both ELF32 and ELF64. Useful tests include files with and without `DT_SONAME`, multiple `DT_NEEDED` libc markers, mismatched expected directory type, malformed or truncated program headers, and opposite-endian ELF fixtures.
