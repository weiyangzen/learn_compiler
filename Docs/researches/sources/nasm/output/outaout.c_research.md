# Research: sources/nasm/output/outaout.c

## Purpose
Implements NASM output backends for Linux a.out and NetBSD/FreeBSD a.out object files.

## Important APIs/Data Structures
Defines relocation, symbol, and section structs; section IDs and symbol flags; global sections `stext`, `sdata`, `sbss`; SAA-backed symbol/string tables; RAA mapping for external symbols; and `of_aout`/`of_aoutb` backend descriptors.

## Control Flow
Initialization allocates sections and special PIC WRT symbols for BSD. Label callbacks build symbol/string tables and parse special type/size metadata. Output callbacks route raw data, reserves, absolute addresses, and PC-relative addresses into section bytes plus relocation records. Cleanup pads sections, fixes relocations for a.out address layout, writes header/sections/relocs/symbols/strings, and frees storage.

## Dependencies
Depends on NASM core/output headers, `saa`, `raa`, scanner/evaluator helpers for symbol sizes, file I/O endian writers, and standard a.out relocation conventions. Compiled only under `OF_AOUT` or `OF_AOUTB`.

## Integration Points
Registers `aout` and `aoutb` output formats with standard macros `aout_stdmac`. Integrates with NASM's segment allocator, backend label registration, `WRT` special symbols, and global `ofile`.

## Risks
Legacy format limitations are explicit: Linux a.out rejects WRT, segment-base references are unsupported, and BSD PIC relocation handling depends on finding suitable global/non-global symbols. Forward symbol sizes require later resolution.

## Test/Build Signals
Assemble fixtures for `.text`, `.data`, `.bss`, extern/common/global symbols, symbol sizes, and BSD PIC `WRT` forms; inspect headers/relocations with a.out-aware tools or linker tests.
