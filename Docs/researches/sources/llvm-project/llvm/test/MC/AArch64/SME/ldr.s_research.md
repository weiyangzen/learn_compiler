# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/ldr.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/ldr.s`
- Purpose: positive tests for loading ZA array slices with `ldr`.
- Important symbols/config: checks bare base form and `#imm, mul vl` addressing; `llvm-objdump` uses `--no-print-imm-hex` to stabilize textual checks.
- Dependencies/integration: assembler/disassembler feature-gated SME testing.
- Risks/study notes: unlike `ld1*`, this targets full `za[w, imm]` slice addressing rather than typed `za?h.?`/`za?v.?` tile fragments.
