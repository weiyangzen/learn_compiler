# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addha-u32.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addha-u32.s`
Positive encoding coverage for `addha` on `.s` tiles under `+sme`, exercising many predicate and Z-register combinations. Key symbols are the ZA tile indices `za0..za3`, two restricted predicates, and exact encoding bytes. Integration role is MC regression for the unsigned-32 horizontal accumulate form; study note: this file is mainly about operand-bit placement because the syntax itself is simple.
