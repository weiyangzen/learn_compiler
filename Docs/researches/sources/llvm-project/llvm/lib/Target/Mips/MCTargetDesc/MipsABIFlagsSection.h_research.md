# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIFlagsSection.h

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIFlagsSection.h`
- Declares `MipsABIFlagsSection`, the in-memory model for `.MIPS.abiflags` data.
- Important fields: ISA level/revision, GPR/CPR sizes, ISA extension, ASE bitmask, `OddSPReg`, `Is32BitABI`, and protected `FpABI`. `FpABIKind` abstracts `.module`/ABI flag FP modes.
- Template helpers derive all fields from a predicate provider with methods like `hasMips64r6()`, `hasMSA()`, `isABI_O32()`, `useSoftFloat()`, `useOddSPReg()`. This keeps the class decoupled from any concrete subtarget class.
- Integration role: a pure metadata adapter between subtarget feature predicates and emitted ELF ABI flags.
- Risks: `setISALevelAndRevisionFromPredicates()` ends in `llvm_unreachable("Unknown ISA level!")`, so predicate libraries must always expose a recognizable base ISA. `getCPR1SizeValue()` deliberately forces `AFL_REG_32` for FPXX, which is subtle and easy to overlook in ABI debugging.
- Study note: `setAllFromPredicates()` is the main entrypoint; it captures the intended derivation order.
