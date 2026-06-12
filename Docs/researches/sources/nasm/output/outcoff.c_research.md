# Research: sources/nasm/output/outcoff.c

## Purpose

`outcoff.c` implements NASM's COFF-family output backends: standard i386 COFF (`coff`), Microsoft Win32 COFF (`win32`), and Microsoft Win64 COFF (`win64`). The file shares most section, symbol, relocation, directive, and serialization logic across the three modes, with mode switches for machine type, flags, relocation encodings, default debug support, and Win64 imagebase handling.

## Important APIs and Data Structures

The exported descriptors are `of_coff`, `of_win32`, and `of_win64`, compiled under their respective `OF_*` guards. Their callbacks route to shared functions such as `coff_gen_init`, `coff_out`, `coff_deflabel`, `coff_section_names`, `coff_directives`, `coff_sectalign`, and `coff_cleanup`.

The file's shared global state includes `win32` and `win64` mode flags, `coff_sects` plus `coff_nsects`, `coff_syms` plus `coff_nsyms`, `coff_strs` plus `strslen`, the default segment `def_seg`, and RAA maps `bsym` and `symval` for external-symbol and common-symbol bookkeeping.

COFF section, relocation, and symbol records are manipulated as `struct coff_Section`, `struct coff_Reloc`, and `struct coff_Symbol` values. This file creates sections, appends relocation lists, writes symbol records into an SAA, and serializes headers and tables.

COMDAT state is stored on sections through fields such as COMDAT name, selection, associated-section number, checksum, and a marker indicating whether the COMDAT symbol has been emitted. Export directives are accumulated in a small `STRING` list and materialized into a `.drectve` section.

## Control Flow

Mode-specific init functions set `win32` and `win64`, then call `coff_gen_init`. Win64 also allocates and labels `..imagebase`, which is later used for `wrt ..imagebase` and default `.pdata`/`.xdata` relocations.

`coff_section_names` sets the default bit width for null section requests, parses section names and attributes, chooses default flags from section names, handles explicit class keywords, alignment, informational/read-only sections, and COMDAT declarations, and creates or updates section entries. COMDAT associative sections may create placeholders so linkers see the associated section before the associative one.

`coff_deflabel` writes user symbols to `coff_syms`. It handles absolute symbols, section-defined symbols, imports/externals, commons, and special-symbol rejection. For COMDAT sections it ensures the required COMDAT symbol appears before other symbols in that section.

`coff_out` maps NASM output records to section bytes and relocation entries. BSS-like sections reject initialized data. Non-BSS reservation in initialized sections is zero-filled. Address and relative relocations select COFF relocation types based on mode: i386 direct and relative relocations for standard/win32, and AMD64 `ADDR64`, `ADDR32`, `ADDR32NB`, and `REL32` for win64. Standard COFF common-variable fixups are applied through `symval`.

Directives handle `export` and Win32 `safeseh`. Exports are emitted into `.drectve` at write time. `safeseh` creates or uses `.sxdata`, searches final symbols, records the handler index, and marks matching symbols as functions.

`coff_write` finalizes exports, ensures Win32 `@feat.00`, validates COMDAT sections, computes file offsets and initial symbol indices, adjusts alignment and relocation overflow flags, writes the COFF header, section headers, section data, relocation tables, symbol table, and string table.

## Dependencies

The file depends on NASM core headers, diagnostics, SAA and RAA storage, expression support indirectly through section handling, output format registration, output helpers, PE/COFF constants and record layouts, timestamp/reproducibility helpers, and optional CodeView debug format `df_cv8` for Win32/Win64. It calls `dfmt->cleanup` and `dfmt->debug_output` when a debug format is active.

## Integration Points

`of_coff` registers `coff` with no debug formats and `.o` output. `of_win32` and `of_win64` register `.obj` output and default CodeView 8 debug support. The format descriptors expose pragma namespaces `coff` and `win`.

Assembler integration points include section directives, `global`/`extern`/`common` labels, `export`, `safeseh`, `sectalign`, `wrt ..imagebase` for Win64, and debug callbacks that receive `coff_DebugInfo` with the target section and relocation context.

## Risks

COFF variants have subtly different relocation semantics; changing shared logic can break either DJGPP-style COFF or Microsoft COFF. Win64 allows `WRT` only for imagebase-related relocations, while standard and Win32 reject `WRT`. COMDAT placeholder insertion and later replacement rely on section ordering assumptions from Microsoft linkers. Relocation overflow handling differs between standard COFF and Win32/Win64. Long names are truncated for standard COFF but stored in string tables for Microsoft modes. Export collection is pass-sensitive and intentionally ignores later passes, so duplicate or changing export input can be fragile.

## Test and Build Signals

Build tests should compile each enabled mode and verify `coff`, `win32`, and `win64` descriptor registration as applicable. Object tests should cover default sections, long section names, alignments up to and above 8192, `.rdata`, `.pdata`, `.xdata`, `.bss`, COMDAT normal and associative declarations, exports, Win32 `safeseh`, common variables, external references, Win64 `wrt ..imagebase`, relocation overflow, CodeView debug callback paths, and reproducible timestamp/file-symbol behavior.
