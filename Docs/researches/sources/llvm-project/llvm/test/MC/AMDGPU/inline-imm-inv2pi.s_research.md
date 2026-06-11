# Research: sources/llvm-project/llvm/test/MC/AMDGPU/inline-imm-inv2pi.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/inline-imm-inv2pi.s`
- Purpose: tiny regression test for inline-immediate pretty-printing of `inv2pi`.
- Important symbols/config: same instruction assembled on `tahiti` and `tonga`; SI prints raw literal `0x3118`, VI prints decoded float `0.15915494`.
- Dependencies: inline-immediate legality tables and asm pretty-printer.
- Integration role: ensures the value never crashes/asserts and prints target-appropriately depending on inline-imm support.
- Risks/study notes: output formatting is target-sensitive by design; this is about printer behavior more than encoding semantics.
