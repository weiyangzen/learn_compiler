# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/dwarf-cfi.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/dwarf-cfi.s`
- Purpose/integration: minimal AArch64 DWARF unwind (`-u`) decode test generated from `.cfi_startproc/.cfi_endproc`.
- Key/risk/study: expected output anchors the CIE defaults for AArch64 (`return_address_register: 30`, CFA `reg31 +0`) and a tiny FDE over a single `ret`; this is a good baseline for architecture-specific register numbering in DWARF dumps.
