# Research: sources/uclibc-ng/include/elf.h

## Purpose
`elf.h` is the public ABI description for ELF objects as seen by uClibc-ng consumers and by runtime/linker code. It defines fixed-width ELF scalar types, 32-bit and 64-bit file structures, dynamic linking records, auxiliary vector records, note records, and many standard, GNU, Sun, and processor-specific constants.

## Important APIs/data structures
There are no callable APIs. The important data structures are `Elf32_Ehdr/Elf64_Ehdr`, `Elf32_Shdr/Elf64_Shdr`, `Elf32_Sym/Elf64_Sym`, `Elf32_Rel/Elf64_Rel`, `Elf32_Rela/Elf64_Rela`, `Elf32_Phdr/Elf64_Phdr`, `Elf32_Dyn/Elf64_Dyn`, `version records (Elf*_Verdef`, `Elf*_Verdaux`, `Elf*_Verneed`, `Elf*_Vernaux)`, `Elf*_auxv_t`, `Elf*_Nhdr`, `move records`, `and MIPS-specific option/liblist records. Helper macros encode and decode packed fields such as ELF*_ST_BIND`, `ELF*_ST_TYPE`, `ELF*_ST_INFO`, `ELF*_ST_VISIBILITY`, `ELF*_R_SYM`, `ELF*_R_TYPE`, `and ELF*_R_INFO`.

## Control flow
The header is declarative. Consumers typically parse an ELF file by validating `e_ident` against `ELFMAG`, reading the header class/data fields, selecting the 32-bit or 64-bit structure family, then walking section headers, program headers, symbol tables, relocation tables, dynamic tags, version tables, auxiliary vectors, or notes according to the offsets and constants defined here.

## Dependencies
The file depends on `<stdint.h> for exact-width integer types and C++ linkage guards. It does not include architecture bits/* headers`, `so most architecture variability is represented through the long lists of EM_*`, `R_*`, `EF_*`, `DT_*`, and note/property constants in this file.

## Integration points
The dynamic loader, link editor tooling, object-file readers, debuggers, core dump readers, and startup/auxv code depend on these definitions. Compiler tests that inspect object files use the same constants for section types, program segment types, symbol classes, relocations, GNU versioning, and `DT_RELR` support.

## Risks
This header is ABI-sensitive: changing scalar widths, struct member order, or constant values breaks binary parsing. The file carries duplicate-looking compatibility names and architecture aliases that should not be deduplicated casually. Relocation families are architecture-specific and incomplete handling in downstream code can appear as linker or loader failures rather than compile errors.

## Test/build signals
Build signals are compile-only compatibility with code including `<elf.h> in C and C++. Runtime signals come from successful dynamic linking`, `loader relocation tests`, `readelf/object parsing tests`, `core-note parsing`, `and architecture-specific relocation suites. A quick smoke test is compiling code that uses Elf32_Ehdr`, `Elf64_Dyn`, `ELF64_R_INFO`, `DT_RELR`, `and a representative R_*` relocation constant.
