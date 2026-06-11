# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-save_any_reg.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-save_any_reg.s`
ARM64 opcode-decoder test for “save any reg” forms. `func` exercises chained `save next` opcodes before a wide vector save/restore pattern, while `func2` uses generic `str` forms for `x0`, `d0`, `q0`, and frame records. Integration role is covering rarely used generalized save encodings; risk is that these opcodes are opaque and easy to miscount.
