# Research: sources/llvm-project/llvm/test/MC/Hexagon/newvalue_jump_ext_imm.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/newvalue_jump_ext_imm.s`
Regression for packets containing both extended immediates and new-value compare-jumps, especially around `.p2align`. Important forms are `r18 = ##65536` / `r19 = ##131072` followed by `cmp.*(...new...) jump`, plus a framed function case; it integrates as encoding/relaxation/layout interaction coverage. Risk is alignment-sensitive drift; study around emitted `immext` placement and preserved packet semantics.
