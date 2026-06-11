# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-gfx9.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-gfx9.s`
- **Purpose:** Large MC regression suite for GFX9-only VOP3/VOP3P-era AMDGPU instructions, especially new half/packed/int forms, `op_sel` handling, literal/immediate encodings, and GPU-specific rejection paths.
- **Important symbols/configuration:** `RUN` lines compare `tahiti`, `hawaii`, `tonga`, and `gfx900`; check prefixes `SICI`, `VI`, `GFX9`, `NOGCN`, `NOSICI`, `NOVI`, `NOGFX9` encode both positive assembly/disassembly expectations and exact error text. The file heavily exercises `op_sel`, `clamp`, `high`, neg/abs modifiers, packed conversions, interpolation ops, and carry/co variants like `v_addc_co_u32`.
- **Dependencies:** Depends on `llvm-mc` AMDGPU assembler/disassembler behavior and `FileCheck` line-relative diagnostics (`[[@LINE-…]]`). Encodings are ABI/tooling relevant because they pin exact opcode bytes and operand modifier bit placement.
- **Integration role:** Acts as a cross-generation contract for when instructions appeared, when operand forms became legal, and how GFX9 renamed or split older VI functionality. It also checks register-size validation regressions for wide operands near the end.
- **Risks:** Very brittle by design: exact encodings, exact diagnostic wording, and relative line checks all break on opcode table, parser, or wording changes. There is duplicated/near-duplicated `op_sel` coverage for interpolation instructions, so bulk edits can silently desync expected aliases.
- **Study notes:** The file is a map of GFX9 feature deltas: GFX9 accepts many `op_sel` forms rejected on VI, while some “legacy” f16 ops remain VI-only aliases. It is also useful for learning constant handling distinctions between inline constants, literals, scalar operands, and GPU-specific clamp legality.
