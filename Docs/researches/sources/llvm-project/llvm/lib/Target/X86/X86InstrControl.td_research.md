# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrControl.td

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrControl.td`
- Purpose: declares x86 control-flow instructions: returns, jumps, conditional branches, calls, tail calls, far transfers, thunk pseudos, and related special forms.
- Important symbols/config: heavy use of per-record flags like `isBranch`, `isTerminator`, `isBarrier`, `isCall`, `isReturn`, `Uses = [EFLAGS]/[ESP]/[RSP]/[SSP]`, and `SchedRW = [WriteJump|WriteJumpLd]`. Many mode predicates gate 16/32/64-bit variants.
- Dependencies: depends on instruction templates like `I`, `Ii8PCRel`, `PseudoI`; condition-code operands; `X86retglue`, `X86iret`, `X86brcond`, `X86call`, `X86NoTrackCall`, `X86NoTrackBrind` DAG nodes from fragments.
- Integration role: this is the central declarative map from IR/SelectionDAG control-flow nodes to architectural encodings and to codegen-only pseudos later expanded or lowered, including MC-lowering substitutions noted in comments.
- Risks: many instructions exist only for codegen or only for the disassembler (`ForceDisassemble`), so opcode availability is not the same as instruction selection availability; 32/64-bit mode predicates and special Win64 `REX_W` forms make tail-call/call lowering sensitive to ABI details.
- Study notes: read in layers: real returns/jumps/calls first, then pseudos (`RET`, `IRET`, `TCRETURN*`, `TAILJMP*`), then special security/import-thunk forms.
