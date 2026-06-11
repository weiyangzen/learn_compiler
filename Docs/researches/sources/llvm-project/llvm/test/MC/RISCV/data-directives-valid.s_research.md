# Research: sources/llvm-project/llvm/test/MC/RISCV/data-directives-valid.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/data-directives-valid.s`
- Purpose: confirms gas-compatible data directives are accepted and do not imply hidden alignment.
- Important symbols/config: emits `.byte/.half/.word/.dword` and synonym directives `.2byte/.4byte/.8byte/.short/.long/.hword`, then inspects raw section bytes with `llvm-objdump -s`.
- Dependencies/integration: ties RISC-V MC parsing to ELF data layout behavior, especially little-endian byte order and no automatic padding between directives.
- Risks/study notes: the comments show the intent clearly: alignment semantics were historically ambiguous, so the repeated packed byte dumps are the real contract this test protects.
