# Research: sources/newlib-cygwin/include/elf/common.h

## Purpose
`elf/common.h` is the shared ELF constants header for BFD. It defines values common to internal and external ELF representations, including identity bytes, file classes, OS ABIs, object types, machines, program headers, section types/flags, notes, symbols, reloc packing macros, dynamic tags, versioning, groups, and auxiliary vector entries.

## Important APIs/Data Structures
The file exposes `EI_*`, `ELFMAG*`, `ELFCLASS*`, `ELFDATA*`, `ELFOSABI_*`, `ET_*`, a large `EM_*` machine registry plus historical GNU values, `PT_*`, `PF_*`, `SHT_*`, `SHF_*`, `NT_*`, `ELF_ST_*`, `STB_*`, `STT_*`, `STV_*`, `ELF32_R_*`, `ELF64_R_*`, `DT_*`, `DF_*`, `VER_*`, `SYMINFO_*`, `GRP_COMDAT`, and `AT_*`.

## Control Flow
There is no runtime code. The macros are consumed by parsers, writers, linkers, loaders, and diagnostic tools as numeric protocol constants and bit-manipulation helpers.

## Dependencies
The header is largely standalone but `ELF64_R_INFO` uses `bfd_vma`, so BFD type context is expected in consumers.

## Integration Points
Every architecture-specific ELF header in this subset relies on ranges and definitions from this file. It is central to BFD ELF backends, objdump/readelf-style tools, linker dynamic-section construction, version processing, and core-note decoding.

## Risks
The machine registry includes official, deprecated, and unofficial values; adding numbers casually risks collisions. Some aliases intentionally share values, such as GNU/Linux OSABI and Solaris/GNU version sections. Relocation packing macros must match 32-bit versus 64-bit ELF class.

## Test/Build Signals
Signals include full ELF target compilation, read/write fixture coverage for ELF32 and ELF64, dynamic-section and symbol-version tests, note decoding fixtures, and checks that architecture headers still compile against shared ranges.
