# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.h

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.h`
- Declares the Xtensa register-info subclass and target requirements around scavenging/liveness.
- Important API: requires register and frame-index scavenging, tracks liveness after RA, exposes callee-saved/preserved masks, reserved regs, frame-index elimination, and frame-register query.
- Dependencies: includes generated register descriptors and target opcode namespace.
- Integration role: backend contract for register allocation, PEI, and frame reference rewriting.
- Study note: the forced `requiresRegisterScavenging`/`requiresFrameIndexScavenging` flags foreshadow the large-offset and branch-relaxation scratch-slot logic elsewhere.
