# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good-zEC12.s

Source group: `group-006948-c63df0f85ff4`
Grouped report: `Docs/researches/groups/group-006948-c63df0f85ff4_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-zEC12.s`
This is the positive MC test for zEC12 and `arch10`. It focuses on newer control-flow, transactional-execution, decimal floating-point conversion, and memory-test/load instructions, with heavy use of fixup verification.

The `RUN` lines check both CPU names. Important symbols/configuration are the branch instructions with explicit fixup expectations: `bpp` uses `FK_390_PC16DBL`, while `bprp` combines two relocations in one instruction (`FK_390_PC12DBL` and `FK_390_PC24DBL`). Other major groups are decimal/extended conversion ops (`cdzt`, `cxzt`, `czdt`, `czxt`), compare-and-trap style memory forms (`clt`, `clgt` and suffixed aliases), translation/date/system ops (`crdte`, `etnd`, `niai`, `ppa`), transactional-execution instructions (`tabort`, `tbegin`, `tbeginc`, `tend`), rotate/insert forms (`risbgn`, `risbgnz`), and atomic/test loads (`lat`, `lfhat`, `lgat`, `llgfat`, `llgtat`, `ntstg`).

Dependencies are broader than pure encoding tables: this file also depends on correct symbol fixup construction and operand parsing for unusual multi-field branch forms and transactional instructions. Its integration role is important for backend/toolchain correctness because these instructions interact with relocation encoding, condition/immediate packing, and specialized zEC12 feature gating.

Risks are concentrated in the more complex encodings. `bprp` is especially fragile because one instruction carries two PC-relative relocations with different widths and offsets. Alias-heavy compare/trap families can mask parser regressions. The transactional instructions are only validated syntactically, so runtime constraints are outside coverage. Study note: this file is useful for learning SystemZ’s mixed-format instructions where branch displacement, mask, base/displacement, and option/immediate fields all coexist in one opcode.
