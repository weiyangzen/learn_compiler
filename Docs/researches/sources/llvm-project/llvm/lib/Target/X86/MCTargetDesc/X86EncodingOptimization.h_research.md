# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86EncodingOptimization.h

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86EncodingOptimization.h`
- Purpose: declares the X86 MC encoding optimization entry points.
- Important symbols: function declarations for VEX shrinking, immediate folding, MOVSX/INCDEC/MOV specialization, accumulator/short-immediate optimization, and long/short immediate opcode mapping.
- Integration role: lightweight public interface for other X86 MC code to request encoding rewrites without pulling implementation details.
- Risks/study notes: the API is purely mutation-based on `MCInst`, so callers must understand that these helpers may rewrite opcode identity and operand layout in place.
