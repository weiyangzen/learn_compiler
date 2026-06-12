# Research: sources/musl/include/elf.h

## Purpose
Defines musl's public ELF object-file and dynamic-linking ABI vocabulary: fixed-width ELF scalar types, 32-bit and 64-bit file records, relocation encodings, dynamic tags, symbol/version records, note constants, and processor-specific machine/relocation values. The file has 3445 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `Elf32_Half`, `Elf64_Half`, `Elf32_Word`, `Elf32_Sword`, `Elf64_Word`, `Elf64_Sword`, `Elf32_Xword`, `Elf32_Sxword`, `Elf64_Xword`, `Elf64_Sxword`, `Elf32_Addr`, `Elf64_Addr`, `Elf32_Off`, `Elf64_Off`, `Elf32_Section`, `Elf64_Section`, plus 42 more. Representative object-like macros/constants include `EI_MAG0`, `ELFMAG0`, `EI_MAG1`, `ELFMAG1`, `EI_MAG2`, `ELFMAG2`, `EI_MAG3`, `ELFMAG3`, `ELFMAG`, `SELFMAG`, `EI_CLASS`, `ELFCLASSNONE`, `ELFCLASS32`, `ELFCLASS64`, `ELFCLASSNUM`, `EI_DATA`, `ELFDATANONE`, `ELFDATA2LSB`, `ELFDATA2MSB`, `ELFDATANUM`, plus 8 more. Function-like macros include `EI_NIDENT`, `SHF_WRITE`, `SHF_ALLOC`, `SHF_EXECINSTR`, `SHF_MERGE`, `SHF_STRINGS`, `SHF_INFO_LINK`, `SHF_LINK_ORDER`, `SHF_OS_NONCONFORMING`, `SHF_GROUP`, `SHF_TLS`, `SHF_COMPRESSED`, `SHF_ORDERED`, `SHF_EXCLUDE`, `ELF32_ST_BIND`, `ELF32_ST_TYPE`, plus 84 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdint.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Used by link editors, loaders, debuggers, core-file tools, and musl's dynamic-linker-facing headers as the stable binary layout contract for ELF files.

## Risks
Most definitions are wire-format ABI constants; incorrect widths, signedness, numeric tags, or relocation values break binary parsing and dynamic linking across architectures.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/elf.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Binary-tool tests should parse representative 32-bit and 64-bit ELF files and validate relocation, dynamic-section, symbol, and note constants.
