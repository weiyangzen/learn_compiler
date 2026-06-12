# Research: sources/valgrind/coregrind/m_debuginfo/readelf.c

## Purpose

`readelf.c` is Valgrind coregrind's ELF debug-info loader for Linux, Solaris, and FreeBSD builds. It recognises native ELF objects, maps executable/shared-object images through `DiImage`, derives loaded section address ranges from program headers and Valgrind's `DebugInfoMapping` records, reads symbol tables, finds external debuginfo files, and hands DWARF/CFI/ARM EXIDX sections to the specialist readers.

The file is split into two main public phases. `ML_(read_elf_object)` reads load-time object facts and primary/dynamic symbols from the main ELF image. `ML_(read_elf_debug)` later resolves full DWARF debug data, including separate `.debug` and alternate debug files. `ML_(check_elf_and_get_rw_loads)` is a lighter verifier used to identify ELF files and count writable load segments before full debug loading.

## Important APIs and Data Structures

- `ML_(is_elf_object_file)(image, n_image, rel_ok)` validates ELF magic, class, endianness, machine, type, section headers, and program headers. It accepts `ET_REL` only when `rel_ok` is true.
- `ML_(read_elf_object)(DebugInfo*)` opens `di->fsm.filename`, validates the ELF, computes section SVMAs/AVMAs/biases, loads `.symtab`, `.dynsym`, Solaris `.SUNW_ldynsym`, and `.eh_frame` data.
- `ML_(read_elf_debug)(DebugInfo*)` locates `.debug_*`, `.zdebug_*`, `.gnu_debuglink`, `.gnu_debugaltlink`, and optional separate debug images, then calls DWARF readers and ARM EXIDX support.
- `ML_(check_elf_and_get_rw_loads)(fd, filename, rw_load_count, from_nsegments)` validates an ELF file from an fd and counts non-executable RW `PT_LOAD` segments, with a correction for merged adjacent mappings.
- `get_elf_symbol_info(...)` filters and translates raw `ElfXX_Sym` entries into Valgrind `SymAVMAs`, size, text/data classification, IFUNC/global flags, and ppc64-specific entry-point metadata.
- `read_elf_symtab__normal` and `read_elf_symtab__ppc64be_linux` consume ELF symbol tables. The ppc64be path uses `TempSymKey`, `TempSym`, and an `OSet` to merge descriptor-derived and real text-symbol facts.
- `DiSlice` is the local section descriptor used throughout the file: image pointer, file/image offset, and byte size. Section slices are validated and may be rewritten by `check_compression`.
- `RangeAndBias` is local to `ML_(read_elf_object)` and records `PT_LOAD` SVMA ranges, mapping bias, and executable/non-executable classification.
- ELF width is abstracted through `ElfXX_*` aliases selected from `VG_WORDSIZE`.

## Control Flow

The ELF recognition path reads the ELF header and rejects images with mismatched magic, word size, byte order, version, machine, missing section string table, missing section headers, or missing program headers for non-relocatable images.

`ML_(read_elf_object)` starts from a `DebugInfo` object whose file mappings have already been accepted. It maps the file with `ML_(img_from_local_file)`, validates headers, records program and section header locations, and builds `svma_ranges` by matching `PT_LOAD` entries against `di->fsm.maps`. The program-header pass also extracts a `DT_SONAME` from `PT_DYNAMIC`, falling back to `"NONE"`.

The section-header pass classifies important loadable sections. It fills `di` fields for `.text`, `.data`, `.sdata`, `.rodata`, `.bss`, `.sbss`, `.got`, `.got.plt`, `.plt`, `.opd`, `.eh_frame`, `.ARM.exidx`, and `.ARM.extab`. For each, it records SVMA, AVMA, size, and bias using the previously computed range-and-bias data. Several platform branches handle PLT placement, ppc64 `.opd`, FreeBSD details, and Solaris DTrace sections.

After loadable sections are understood, `ML_(read_elf_object)` locates symbol and frame sections in the main image using the `FIND_MIMG` macros. It reads normal or ppc64be symbol tables and passes each discovered `.eh_frame` slice to `ML_(read_callframe_info_dwarf3)`. It then releases the transient image and range array.

`ML_(read_elf_debug)` reopens the main image and scans non-loadable debug sections. If `.debug_info` is not present, it searches for a separate debug file by GNU build-id, `.gnu_debuglink` CRC, configured extra path/server, or Linux `debuginfod-find`. If present, `.gnu_debugaltlink` triggers a separate alternate debug image lookup with build-id matching. Once all main/debug/alternate slices are resolved, it reads any extra `.symtab`, `.debug_frame`, DWARF line/info/type/location/ranges sections, and optional ARM32 `.ARM.exidx` when no CFI records have already been acquired.

## Dependencies

This file depends heavily on Valgrind's debug-info infrastructure: `DebugInfo`, `DebugInfoMapping`, `DiImage`, `DiSlice`, `DiCursor`, `DiSym`, `SymAVMAs`, `CfiExpr`, `DiCfSI`, `XArray`, and `OSet` helpers from the private debug-info headers. Image reads are routed through `ML_(img_get)`, `ML_(img_valid)`, `ML_(img_strdup)`, `ML_(img_mark_compressed_part)`, and related helpers.

It includes platform ELF definitions from `<elf.h>` and uses many `VGO_*`, `VGP_*`, and `VGA_*` compile-time branches. It calls out to `priv_readdwarf.h`, `priv_readdwarf3.h`, and `priv_readexidx.h` for DWARF and ARM EHABI parsing. It also depends on core options such as `VG_(clo_extra_debuginfo_path)`, `VG_(clo_debuginfo_server)`, `VG_(clo_enable_debuginfod)`, `VG_(clo_allow_mismatched_debuginfo)`, `VG_(clo_read_var_info)`, and `VG_(clo_read_inline_info)`.

External debug lookup uses local filesystem images, optional debug-info server images, and on Linux a fork/exec pipeline to `debuginfod-find` when `DEBUGINFOD_URLS` and the option gate allow it.

## Integration Points

The primary integration surface is `DebugInfo`: the file populates section presence flags, address ranges, mapping biases, symbol table entries, string pools, soname, debug filename, CFI records, and DWARF-derived variable/inline information. It assumes `di->fsm.maps` already represents accepted runtime mappings and that `di->fsm.have_rx_map` is true.

Symbol integration goes through `ML_(addStr)` and `ML_(addSym)`. Frame/unwind integration goes through `ML_(read_callframe_info_dwarf3)` for `.eh_frame` and `.debug_frame`, and through `ML_(read_exidx)` for ARM32 EHABI unwind data. Full DWARF integration goes through `ML_(read_debuginfo_dwarf3)` and optionally `ML_(new_dwarf3_reader)`.

Separate debug-file integration follows GNU conventions: `/usr/lib/debug/.build-id/`, `.gnu_debuglink` plus CRC32, `.gnu_debugaltlink` plus build-id, configured extra paths, configured debug-info server, and Linux debuginfod. The debug-image section pass re-derives debug SVMAs and biases so DWARF addresses can be translated back to the live object.

## Risks

This file is dense and platform-sensitive. Many correctness assumptions depend on section headers, program headers, and runtime mappings being mutually consistent. The code often converts file layout into runtime addresses by bias arithmetic; off-by-one or wrong-segment selection can misclassify symbols or corrupt debug ranges.

Compressed debug handling supports ELF `SHF_COMPRESSED` with zlib/zstd markers and old `.zdebug_*` `ZLIB` headers. Unsupported compression is a hard symbol error, and malformed compressed section sizes may affect downstream image reads.

Symbol filtering has architecture-specific edge cases: ppc64be `.opd` descriptor dereferencing, ppc64le local-entry bits, Android zero-sized function symbols, PLT/GOT exclusions, and relaxed text-range checks via `ML_(find_rx_mapping)`. These are high-regression areas because they encode ABI quirks rather than simple ELF rules.

Separate debug handling deliberately permits a last-ditch mismatched mode. The comments note that this is dangerous and can lead to assertions if the wrong file is loaded. Alternate debug-file path handling also follows symlinks and relative names, so path resolution bugs can break split DWARF setups.

ARM EXIDX reading is explicitly done from the running mapped image, with comments noting that full readability is not checked through the address-space manager before dereferencing.

## Test and Build Signals

The file is only built when one of `VGO_linux`, `VGO_solaris`, or `VGO_freebsd` is defined. Architecture branches cover x86, amd64, ARM, ARM64, ppc32, ppc64be/le, s390x, MIPS, NanoMIPS, RISC-V, and OS-specific variants, so build coverage must include representative platform configurations.

Useful runtime signals are the warnings from `ML_(symerr)`, verbose messages under `VG_(clo_verbosity) > 1`, and `TRACE_SYMTAB`/`trace_cfi` output. Functional tests should exercise main-image symbols, dynamic symbols, `.eh_frame`, `.debug_frame`, split debug by build-id, `.gnu_debuglink` CRC mismatch, alternate debug files, compressed `.debug_*` sections, zero-sized Android-like symbols, ppc64 `.opd` handling, and ARM32 EXIDX fallback when no CFI is present.

`ML_(check_elf_and_get_rw_loads)` has its own build/runtime signal: correct RW segment counts in the presence of multiple RW `PT_LOAD` entries and merged adjacent mappings. Regressions there affect whether the loader expects one or more writable mappings before full debug-info reading begins.
