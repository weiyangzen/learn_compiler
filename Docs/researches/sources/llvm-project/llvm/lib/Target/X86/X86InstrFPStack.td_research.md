# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFPStack.td

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFPStack.td`
- Purpose: describes x87 FP-stack instructions, plus pseudo forms used before stackification and patterns for loads/stores/conversions/arithmetic/compares/control.
- Important symbols/config: the file distinguishes pseudo `FpI_`/`FpIf32`/`FpIf64` instruction-selection forms (`*_Fp*`) from real emitted `FPI` forms. FP form metadata (`ZeroArgFP`, `OneArgFPRW`, `CompareFP`, `CondMovFP`) and predicates like `FPStackf32`, `FPStackf64`, `HasCMOV`, `HasSSE3` are central.
- Dependencies: depends heavily on FP-specific DAG nodes and fragments from `X86InstrFragments.td` such as `X86fld`, `X86fst`, `X86fild*`, `X86fist*`, `X86fp_to_i*mem`, plus `FPCW`, `FPSW`, `ST0`, `RSTi` register semantics.
- Integration role: this is the declarative contract between generic FP operations and LLVM’s x87-specific stackifier/emission pipeline; comments explicitly describe the two-phase pseudo-to-real transformation after register allocation.
- Risks: x87 stateful side effects are extensive (`FPCW`, `FPSW`, popping behavior, exception behavior), and many pseudos intentionally hide those details until later passes. Several comments note irregular assembly syntax and even a register allocator workaround for `CWD/CDQ/CQO`-style defs elsewhere.
- Study notes: read the long comment explaining pseudo vs real instruction families before looking at individual defs; then focus on arithmetic multiclasses, load/store families, compare families, and finally the non-instruction `Pat` rules at the bottom.
