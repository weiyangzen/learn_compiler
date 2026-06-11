# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA.td

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA.td`
- Purpose: defines FMA3 and FMA4 fused multiply-add instruction families, including packed/scalar, register/memory, intrinsic-helper, and commuted opcode forms.
- Important symbols/config: the core multiclasses are `fma3p_rm_{132,213,231}`, `fma3s_rm_{132,213,231}`, `fma3s_rm_int`, `fma4s`, and `fma4p`. Common flags include `Constraints = "$src1 = $dst"`, `isCommutable = 1`, `Uses = [MXCSR]`, and `mayRaiseFPException = 1`.
- Dependencies: relies on `FMA3`/`FMA3S`/`FMA4` instruction templates, vector/scalar register classes, load fragments, SSE execution domains, and FMA-related DAG operators like `any_fma`, `X86any_Fmsub`, `X86Fmaddsub`.
- Integration role: this file is the declarative source for large swaths of FMA encoding space and also encodes how SelectionDAG patterns map scalar-vector moves and operand permutations onto the right 132/213/231 opcode.
- Risks: operand commutation is nontrivial because opcode form changes with operand order; memory forms have stricter commutation limits; duplicate-pattern avoidance is handled by deliberate operand reordering in some `m` patterns, which is easy to miss during maintenance.
- Study notes: first read the top comment on 132/213/231 commuting rules, then inspect one packed multiclass and one scalar multiclass end-to-end, then compare the scalar intrinsic helper patterns near `scalar_fma_patterns`.
