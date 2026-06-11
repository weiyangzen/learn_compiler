# Research: sources/llvm-project/llvm/test/MC/Xtensa/boolean.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/boolean.s`
This test requires `+bool` and covers boolean-register instructions such as `all4/all8`, `any4/any8`, `andb/orb/xorb` and complement variants, boolean branches `bt/bf`, boolean-conditioned moves `movf/movt`, and access to special register `br`. Integration role: feature-gated instruction enablement plus encoding of the `b*` register class. Study note: it also demonstrates branch fixup behavior for boolean branches, not just ALU ops.
