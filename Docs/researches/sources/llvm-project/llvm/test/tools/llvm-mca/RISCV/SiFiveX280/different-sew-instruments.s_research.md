# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/different-sew-instruments.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/different-sew-instruments.s`
- Purpose: similar instrumentation test for SEW overrides, using divide as an SEW-sensitive opcode.
- Important symbols/config: comment directives set `LMUL M1`, then `SEW E8`, later `SEW E64`; both `vdiv.vv` instances are modeled identically at 128/128 here.
- Dependencies/integration: uses timeline mode and comment-driven instrumentation state; relies on X280 divider modeling.
- Risks/study notes: despite the filename, this mostly asserts the mechanism accepts SEW directives and produces stable results; because both checked costs match, it is weaker at catching accidental SEW sensitivity changes than other files.
