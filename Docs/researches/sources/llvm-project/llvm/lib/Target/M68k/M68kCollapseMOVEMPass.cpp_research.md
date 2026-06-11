# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kCollapseMOVEMPass.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kCollapseMOVEMPass.cpp`
- Purpose: machine pass that collapses sequential `MOVEM` loads/stores into one wider `MOVEM`.
- Important symbols: `MOVEMState`, `ProcessMI`, `Finish`, `runOnMachineFunction`, `createM68kCollapseMOVEMPass`.
- Dependencies: frame/register info to constrain base registers to stack/base/frame pointer family, machine instruction builders.
- Integration role: late code-size/quality optimization after pseudo expansion and frame setup.
- Risks/study notes: only contiguous ascending/descending masks and offsets are merged; any duplicate register, mixed order, or non-supported base register aborts combining.
