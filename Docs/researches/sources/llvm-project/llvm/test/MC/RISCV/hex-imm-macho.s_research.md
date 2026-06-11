# Research: sources/llvm-project/llvm/test/MC/RISCV/hex-imm-macho.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/hex-imm-macho.s`
- Purpose: checks how immediates are printed for a Mach-O RISC-V target with `--riscv-no-aliases`.
- Important symbols/config: decimal source literals are expected to print in hex for `andi`, `ori`, `xori`, `c.andi`, `auipc`, and `lui`.
- Dependencies/integration: targets disassembler/printer formatting behavior specific to the Mach-O triple and no-alias mode.
- Risks/study notes: this is output-format policy, not encoding behavior. It matters for toolchain consistency across object formats.
