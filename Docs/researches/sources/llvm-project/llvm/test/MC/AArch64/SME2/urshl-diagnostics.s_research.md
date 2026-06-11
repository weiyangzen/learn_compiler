# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/urshl-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/urshl-diagnostics.s`
Negative parser test for `urshl`, which has richer operand structure than the conversion files. It validates fixed-size vector lists, list alignment, restricted single shift-register ranges (`z0..z15` of matching type), and suffix correctness across byte/halfword/word/dword forms. Integration role is substantial because `urshl` accepts both scalar shift-register and vector-list shift operands, so parser ambiguity is higher. Study note: the explicit messages reveal separate rules for 2-register and 4-register grouped forms.
