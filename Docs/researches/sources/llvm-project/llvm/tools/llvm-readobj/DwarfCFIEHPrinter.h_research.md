# Research: sources/llvm-project/llvm/tools/llvm-readobj/DwarfCFIEHPrinter.h

Source group: `group-007214-3f01a1598020`
Grouped report: `Docs/researches/groups/group-007214-3f01a1598020_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/DwarfCFIEHPrinter.h`

Purpose: header-only ELF unwind-info printer for DWARF-based exception handling data. It prints both the GNU `.eh_frame_hdr` program header table and parsed `.eh_frame` CFI records.

Important symbols/configuration:
- `DwarfCFIEH::PrinterContext<ELFT>`: templated on ELF class/endianness; owns `ScopedPrinter` and `ELFObjectFile`.
- `printUnwindInformation()`: scans program headers for `PT_GNU_EH_FRAME`, then sections for `.eh_frame`.
- `printEHFrameHdr()`: decodes `.eh_frame_hdr` manually with `DataExtractor`, validates supported encodings, prints header/table entries, and enforces monotonically increasing `initial_location`.
- `printEHFrame()`: builds a relocation-aware `DWARFContext`, parses `DWARFDebugFrame` in EH mode, then prints CIE/FDE metadata and CFI programs via `printCFIProgram`.
- `findSectionByAddress()`: helper to map a program-header virtual address back to a section.

Dependencies:
- ELF object APIs: `ELFObjectFile`, `ELFFile`, section/program-header ranges.
- DWARF stack: `DWARFContext`, `DWARFDataExtractor`, `DWARFDebugFrame`, `DWARFCFIPrinter`.
- Format helpers from `llvm/Support/Format.h`, endian traits from `ELFT`, and global `reportError`.

Integration role:
- Provides the ELF-side unwind printer used by `llvm-readobj` when unwind info is encoded in DWARF EH data instead of COFF/WinEH formats.
- Bridges raw segment/section bytes into higher-level DWARF frame parsing while still exposing the `.eh_frame_hdr` search table explicitly.

Risks:
- `.eh_frame_hdr` support is deliberately narrow: only version `1`, specific `eh_frame_ptr_enc`, `fde_count_enc`, and `table_enc` values are accepted.
- The code treats mismatched `p_memsz`/`p_filesz`, unsupported encodings, or out-of-order search-table entries as fatal errors.
- `findSectionByAddress()` matches only exact `sh_addr`, so “corresponding section” reporting depends on precise header/section alignment.

Study notes:
- The split between `printEHFrameHdr()` and `printEHFrame()` mirrors the ELF runtime model: a compact binary-search table plus the full CFI stream.
- `DWARFContext::create(...ProcessDebugRelocations...)` is the key detail for understanding why `.eh_frame` parsing can print relocated PC begin values correctly.
- Because this is a header-only template implementation, changes here affect all instantiated ELF variants at compile time.
