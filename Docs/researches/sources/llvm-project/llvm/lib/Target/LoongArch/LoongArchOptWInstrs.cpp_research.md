# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchOptWInstrs.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchOptWInstrs.cpp`
Purpose: optimizes LA64 `*W` / `*D` machine instructions by removing redundant sign-extensions and converting between W-suffixed and D-suffixed forms based on demanded high bits.
Important symbols/configuration: pass stats `NumRemovedSExtW`/`NumTransformedToWInstrs`; CLI switches `loongarch-disable-sextw-removal` and `loongarch-disable-cvt-to-d-suffix`; analysis helpers `hasAllNBitUsers`, `isSignExtendingOpW`, `isSignExtendedW`, and opcode map `getWOp`.
Dependencies: `LoongArchMachineFunctionInfo` for known sign-extended live-ins, `MachineRegisterInfo` use-def walks, subtarget feature `hasDiv32`, and target preference `preferWInst()`.
Integration role: added during machine SSA optimization on LoongArch64; canonicalizes arithmetic/load forms and removes `ADDI.W rd, rs, 0`-style sexts when provably redundant.
Risks: this pass is entirely dataflow/semantics-driven and conservative by opcode whitelist; a missed or misclassified opcode can cause either lost optimization or wrong-code. It only handles one-def instructions in the demand analysis.
Study notes: `hasAllNBitUsers` is the key mental model: it propagates “only low N bits matter” through a curated MI graph. The sign-extension reasoning also reaches back to call return attributes via preceding call/copy patterns.
