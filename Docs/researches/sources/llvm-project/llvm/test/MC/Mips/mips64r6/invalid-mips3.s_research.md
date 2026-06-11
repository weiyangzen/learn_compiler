# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips3.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips3.s`
- Purpose/coverage: negative `llvm-mc` test for `-mcpu=mips64r6` on a `mips64` triple, asserting older MIPS III-era instructions like `addi`, `bgezal`/`bltzal`, `mult*`, `dmult*`, `mfhi`/`mflo`, `mthi`/`mtlo`, and trap-immediate forms are rejected with “instruction requires a CPU feature not currently enabled”.
- Notes: Uses stderr `FileCheck` with line anchors, so wording/line shifts are fragile. The comments explicitly document that `ddiv*`/`div*` moved to `valid.s`, which is useful when tracing ISA re-encodings rather than simple removals.
