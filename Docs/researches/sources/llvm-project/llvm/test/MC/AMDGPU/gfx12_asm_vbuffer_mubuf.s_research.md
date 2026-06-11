# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vbuffer_mubuf.s

Source group: `group-006817-f46ec2a4aa9b`
Grouped report: `Docs/researches/groups/group-006817-f46ec2a4aa9b_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vbuffer_mubuf.s`

- **Purpose:** Exhaustive MC assembler test for GFX12 `vbuffer`/`mubuf` instructions. It validates both successful encoding emission and expected parse/operand failures for loads, stores, format loads/stores, D16 variants, and a large atomic instruction surface.
- **Important symbols/configuration:** Two `RUN:` lines drive `llvm-mc` with `-triple=amdgcn -mcpu=gfx1200`; one checks `-show-encoding`, the other uses `-filetype=null` plus `not` to assert diagnostics. The file stresses operand forms like `off` vs `v0`, `idxen`/`offen`, SGPR resource tuples such as `s[8:11]`/`s[12:15]`/`s[96:99]`, scalar offset sources `s3`/`s101`/`m0`, and max 24-bit immediate `offset:8388607`. It also validates GFX12 memory-policy operands such as `th:TH_LOAD_*`, `th:TH_STORE_*`, `th:TH_ATOMIC_*`, and `scope:SCOPE_*`.
- **Dependencies:** Relies on `llvm-mc`, `FileCheck`, AMDGPU target-specific assembler parsing, opcode tables, operand validation, and encoding logic for `gfx1200`.
- **Integration role:** This is a regression barrier for frontend assembly syntax and backend encoding stability. It confirms that canonical GFX12 MUBUF forms accept the new memory semantics operands while rejecting legacy modifier spellings like `glc`, `slc`, `dlc`, and invalid literals in the SGPR-offset slot.
- **Risks:** The test is very broad but also brittle: exact byte encodings and exact diagnostic text are pinned. Because the matrix is hand-expanded, maintenance errors are easy; one check line visible in the prompt appears truncated (missing the closing `]` in an encoding comment), which would be a likely failure point if present in-tree.
- **Study notes:** The instruction family naming is systematic: width/type is encoded in the mnemonic suffix (`b32`, `u16`, `d16_format_xyzw`, etc.), vector destination width tracks returned/stored lanes, and the checked encodings show recurring field positions. The seventh/eighth bytes visibly carry memory-policy and `idxen`/`offen` bits, making this file useful as a quick map from syntax to encoded control fields.
