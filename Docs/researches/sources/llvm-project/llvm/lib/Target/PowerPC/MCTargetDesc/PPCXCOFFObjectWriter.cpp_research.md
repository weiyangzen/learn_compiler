# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCXCOFFObjectWriter.cpp

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCXCOFFObjectWriter.cpp`
- Purpose: maps PPC MC fixups/specifiers to XCOFF relocation types and encoded sign/size fields.
- Important symbols: `PPCXCOFFObjectWriter::getRelocTypeAndSignSize` handles `fixup_ppc_half16`, DS/DQ variants, branch relocations, and `FK_Data_4`/`FK_Data_8`; `SignBitMask` models assembler-style signedness tagging.
- Dependencies: PPC fixup enums, `PPCMCAsmInfo` specifiers, XCOFF relocation constants, `MCXCOFFObjectTargetWriter`.
- Integration role: final object-file relocation selection for PPC-on-XCOFF, especially TOC and AIX TLS relocations.
- Risks: unsupported fixup/specifier combinations call `report_fatal_error` or `llvm_unreachable`; comments note sign-bit behavior is based on incomplete AIX assembler understanding, so compatibility edges may remain.
- Study notes: DS/DQ relocations reject PC-relative use explicitly, and branch relocations encode logical 26-bit offsets even though the instruction field is 24 bits due to alignment.
