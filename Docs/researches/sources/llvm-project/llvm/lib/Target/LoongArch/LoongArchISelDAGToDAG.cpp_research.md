# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelDAGToDAG.cpp

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchISelDAGToDAG.cpp`
Custom DAG-to-DAG instruction selector logic layered on top of generated `SelectCode`. It special-cases constants via `LoongArchMatInt::generateInstSeq`, frame indices, vector bitcasts, constant vector splats (`[x]vrepli*`, `VLDI/XVLDI`), inline-asm memory constraints, address forms, shift-mask canonicalization, sign/zero-extended-i32 recognition, and vector-splat immediate predicates used by selection patterns. Integration role is to close gaps left by auto-generated selection and to normalize DAGs into LoongArch-friendly shapes; main risks are silent missed combines/select opportunities and tight coupling to subtarget features like LSX/LASX and GRLen width.
