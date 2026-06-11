# Research: sources/llvm-project/llvm/test/MC/RISCV/data-directives-invalid.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/data-directives-invalid.s`
- Purpose: negative test for out-of-range literals on RISC-V-supported data directives.
- Important symbols/config: checks `.byte`, `.half`, `.short`, `.hword`, `.2byte`, `.word`, `.long`, `.4byte`, `.dword`, `.8byte` under both `riscv32` and `riscv64`.
- Dependencies/integration: exercises generic MC data directive parsing as exposed through the RISC-V target driver.
- Risks/study notes: useful for distinguishing two error phrasings: most directives report `out of range literal value`, while `.dword/.8byte` use `literal value out of range for directive`. That wording difference is part of the locked behavior here.
