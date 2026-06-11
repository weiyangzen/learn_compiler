# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/i386-debug-rdata.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/i386-debug-rdata.yaml`
Purpose: synthetic 32-bit PE/COFF executable with debug directory located in `.rdata`. Important symbols/configuration: PE optional header `Debug` directory points to RVA 8192, `.rdata` payload includes CodeView/PDB data, and multiple DWARF-like `.debug_*` sections are also present. Dependencies/integration: used to test objcopy behavior around debug-directory-bearing `.rdata`. Risks/study notes: debug metadata is embedded in section contents, so section-copying logic must preserve RVA/size relationships.
