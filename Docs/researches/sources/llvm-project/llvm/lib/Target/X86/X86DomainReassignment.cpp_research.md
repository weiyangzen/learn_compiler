# Research: sources/llvm-project/llvm/lib/Target/X86/X86DomainReassignment.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86DomainReassignment.cpp`
- Machine SSA optimization that tries to move whole virtual-register “closures” from GPR classes into AVX-512 mask-register classes when the closure can be converted instruction-for-instruction and the cost model predicts fewer cross-domain copies.
- Main abstractions are `Closure`, the `InstrConverterBase` family, and `initConverters`, which registers specific GPR-to-K conversions such as `MOV`, bitwise ops, shifts, and some zero-extends; `buildClosure` grows through defs/uses while excluding address-computation users, and `reassign` mutates register classes plus instruction forms.
- Risks and study notes: only GPR->mask is supported and only when AVX512+BWI are available; profitability is a very simple extra-instruction cost sum; one visible anomaly is `EnclosedEdges[Reg] = C.getID()` inside the worklist loop, which appears to record the seed register instead of `CurReg` and is worth auditing.
