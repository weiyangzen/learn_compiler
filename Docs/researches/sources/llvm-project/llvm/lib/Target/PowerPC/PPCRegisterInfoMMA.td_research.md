# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfoMMA.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfoMMA.td`
- Purpose: TableGen extension for MMA accumulator register modeling.
- Key symbols: subregs `sub_pair0`, `sub_pair1`; registers `ACC0-7`, `UACC0-7`, `SPEACC`; classes `ACCRC`, `UACCRC`, `VSRpRC`; operands `acc`, `uacc`, `vsrpevenrc`.
- Register semantics: `ACC` represents primed accumulators, `UACC` unprimed accumulators sharing the same underlying paired-VSR structure; comments explain why the allocator must distinguish them.
- Allocation behavior: `ACCRC` gets highest priority, `UACCRC` slightly lower, `VSRpRC` is ordered to reduce interference with accumulators and favor upper VSX space first.
- Dependencies: Builds directly on VSR pair definitions from `PPCRegisterInfo.td` and operand helpers from `PPCRegisterClasses.td`.
- Integration role: Drives allocator behavior and enables C++ logic for accumulator copy/spill lowering and hint generation.
- Risks/study notes: Priority comments and actual numeric priorities must stay coherent with allocator expectations. C++ code assumes `ACCn`, `UACCn`, and `VSRpn` numbering correspond arithmetically.
