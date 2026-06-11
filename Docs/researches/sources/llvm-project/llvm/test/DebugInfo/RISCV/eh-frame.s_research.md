# Research: sources/llvm-project/llvm/test/DebugInfo/RISCV/eh-frame.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/RISCV/eh-frame.s`
- Purpose: assembly test checking generated `.eh_frame` CIE/FDE encoding for RV32 and RV64.
- Important symbols/config: `llvm-mc` on `riscv32` and `riscv64`, `.cfi_startproc`/`ret`/`.cfi_endproc`, `FileCheck` asserts version, augmentation `"zR"`, data alignment `-4` vs `-8`, return address column `1`, augmentation data `1B`, and FDE range.
- Dependencies/integration: depends on MC emitter, DWARF CFI lowering, and `llvm-dwarfdump -eh-frame`.
- Risks/study notes: comment calls out a known divergence from GNU `gas`; the test locks LLVM’s chosen alignment semantics and PC-relative FDE pointer encoding.
