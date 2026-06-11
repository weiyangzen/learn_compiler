# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Target/X86/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Target/X86/BUILD.gn`
Builds `LLVMBOLTTargetX86`, the X86-specific BOLT target layer. It depends on `Core`, `Utils`, `MCDisassembler`, and `X86/MCTargetDesc`, and explicitly includes LLVM’s internal X86 headers. Integration role is target-specific instruction semantics/symbolization; risk is the same private-header coupling as AArch64.
