# Research: sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrFormats.td

Source group: `group-006530-02da008801b9`
Grouped report: `Docs/researches/groups/group-006530-02da008801b9_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrFormats.td`
- Purpose: defines the core reusable instruction-format classes for the general microMIPS ISA, covering 16-bit and 32-bit encodings and FP/control/memory subformats.
- Important symbols/configuration: `MicroMipsInstBase` and `MicroMipsInst16` establish the common instruction model (`Namespace = "Mips"`, `DecoderNamespace = "MicroMips"`, `EncodingPredicates = [InMicroMips]`, 16-bit `Size = 2`); numerous encoding classes model arithmetic, immediate, branch, jump, memory, LL/SC, FPU, coprocessor, compact-branch, cache/prefetch, synchronization, and special/system instructions.
- Dependencies: relies on generic TableGen `Instruction`, `PredicateControl`, `Format`, and many MIPS-wide predicates/types; downstream `.td` files use these classes to define actual instructions.
- Integration role: foundational encoding vocabulary for the entire non-r6 microMIPS backend, including integer, FP, coprocessor, system, and compact instruction families.
- Risks/study notes: this file encodes many architecturally overloaded formats, so downstream semantic classes must supply the right decoder method/predicates; several fields are intentionally synthetic or partially filled later (`MOVEP_FM_MM16` special rd encoding), which means encoder support outside TableGen is required; any change here has broad blast radius across integer, FP, and DSP microMIPS definitions.
