# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-unsized-memory.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-unsized-memory.s`
Purpose: verify the Intel parser can infer unsized memory operands when the instruction/register context is unambiguous. Important symbols/config: plain `mov [rax], al/ax/eax/rax`, `movdqa [rax], xmm0`, `vmovdqa [rax], ymm0`, `vaddps zmm1, zmm1, [rax]`, and `lea r9d, [r15d+1]`. Integration role: tests successful size deduction rather than ambiguity rejection; risk/study note: comments note a deliberate limit around 80-bit/xword memory, which is the key boundary to remember.
