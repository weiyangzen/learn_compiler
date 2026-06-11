# Research: sources/llvm-project/llvm/test/MC/AArch64/align.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/align.s`
- Purpose: validates `.p2align` code padding in little- and big-endian AArch64 object output.
- Important symbols/configuration: padding inserted between `mov` instructions must decode as two `nop`s before the final aligned `mov`.
- Dependencies/integration: object emission plus objdump disassembly under both `aarch64` and `aarch64_be`.
- Risks/study notes: useful for confirming that executable alignment padding is architecture-appropriate instruction fill, not raw zeros.
