# Research: sources/llvm-project/llvm/test/MC/X86/SSSE3-32.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SSSE3-32.s`
- Purpose: broad 32-bit SSSE3 encoding test.
- Important coverage: tests both MMX and XMM forms for `pabs*`, `palignr`, `phadd*`, `phsub*`, `pmaddubsw`, `pmulhrsw`, `pshufb`, `psign*` over many addressing modes.
- Configuration/details: highlights the MMX/XMM split via absence/presence of `66` prefix, and validates immediate-bearing `palignr` with trailing imm8.
- Dependencies: relies on operand-class resolution between `%mm` and `%xmm`, opcode-map selection (`0f 38` vs `0f 3a`), and 32-bit addressing emission.
- Integration role: important regression net because SSSE3 instructions often exist in parallel MMX and XMM encodings that can be mismatched by parser or matcher changes.
- Risks/study notes: great structural coverage, but instruction semantics and saturation behavior are out of scope; immediate space for `palignr` is only sampled at zero.
