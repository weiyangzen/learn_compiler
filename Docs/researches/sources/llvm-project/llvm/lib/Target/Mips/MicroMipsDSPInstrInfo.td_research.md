# Research: sources/llvm-project/llvm/lib/Target/Mips/MicroMipsDSPInstrInfo.td

Source group: `group-006530-02da008801b9`
Grouped report: `Docs/researches/groups/group-006530-02da008801b9_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsDSPInstrInfo.td`
- Purpose: defines concrete microMIPS DSP instructions across DSP rev1/rev2/rev3, including encodings, semantic descriptions, aliases, and some DAG patterns.
- Important symbols/configuration: large `_ENC` inventory for saturating arithmetic, dot-product, extract, shift, pack, compare, DSP control, and branch ops; `_DESC` bases attach operand lists, asm strings, LLVM intrinsic mappings (`int_mips_*`), and special defs/uses such as `DSPOutFlag20/22/23`, `DSPPos`, `DSPEFI`; final `def` set gates instructions with `DspMMRel`, `ISA_DSPR2`, `ISA_DSPR3`, or `ISA_MICROMIPS32_NOT_MIPS32R6`.
- Dependencies: consumes format classes from `MicroMipsDSPInstrFormats.td` and many generic DSP description bases/pattern operators defined elsewhere.
- Integration role: source of generated assembler/disassembler/codegen support for the microMIPS DSP ASE, including control-register effects and intrinsic lowering hooks.
- Risks/study notes: side-effect modeling is significant here because many ops define hidden DSP status/overflow/position registers; revision gating matters because similarly named ops appear across DSP rev levels; alias coverage is sparse, so most semantics are explicit instruction defs rather than shorthand syntax.
