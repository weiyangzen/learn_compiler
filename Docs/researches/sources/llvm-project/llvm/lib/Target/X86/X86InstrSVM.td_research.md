# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrSVM.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSVM.td`
- Purpose: defines AMD SVM system instructions for the X86 backend as TableGen records; this is assembler/disassembler and MC/codegen metadata, not optimizer logic.
- Important symbols/config: `VMMCALL`, `STGI`, `CLGI`, `SKINIT`, `VMRUN{32,64}`, `VMLOAD{32,64}`, `VMSAVE{32,64}`, `INVLPGA{32,64}`. All are grouped under `let SchedRW = [WriteSystem]`.
- Dependencies: relies on generic X86 TableGen helpers like `I`, `TB`, `Requires`, register names (`EAX`, `RAX`, `ECX`), and mode predicates `Not64BitMode` / `In64BitMode`.
- Integration role: contributes instruction encodings, asm strings, implicit register uses, and mode gating to the generated X86 instruction tables. `Uses` captures architecturally implicit operands for correctness in asm parsing/disassembly and machine modeling.
- Risks: these definitions have empty semantic patterns (`[]`), so they are primarily descriptive; if implicit defs/uses or predicates are incomplete, backend consumers may mis-model side effects. `INVLPGA64` uses `[RAX, ECX]` rather than `RCX`, which is intentional-looking but worth double-checking when tracing operand width conventions.
- Study notes: compare with `X86InstrVMX.td` and `X86InstrTDX.td` to see the common pattern for privileged virtualization instructions: fixed opcode/mrm, `WriteSystem`, and mode-specific 32/64-bit variants.
