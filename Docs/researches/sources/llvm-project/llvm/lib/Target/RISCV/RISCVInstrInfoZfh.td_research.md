# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZfh.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZfh.td`
- Purpose: major half-precision floating-point backend file for both standard `Zfh/Zfhmin` and integer-register variants `Zhinx/Zhinxmin` plus D/Zdinx interactions.
- Important symbols/configuration: SDNodes for half-width FMV semantics; custom `GPRAsFPR16` / `FPR16INX`; multiple `ExtInfo` variants driving repeated `foreach` instruction generation; instruction inventory includes loads/stores (`FLH/FSH`, `LH_INX/SH_INX`), arithmetic/FMA, sign-injection, min/max, compare/classify, integer conversions, cross-width conversions (`H<->S`, `H<->D`), moves (`FMV_X_H`, `FMV_H_X`), and RV32/RV64 integer conversion patterns.
- Dependencies: deeply connected to generic FP TableGen templates, ext-specific predicates, and existing single/double FP infrastructure. Uses many shared pseudo helpers (`PseudoQuietFCMP`, `PseudoFROUND`, `PseudoFloatLoad`, `SelectCC_GPR_rrirr`).
- Integration role: this is both ISA definition and lowering policy for half precision across standard FP register files and Zhinx integer-register emulation. It also provides assembler aliases (`fmv.h`, `fabs.h`, `fneg.h`, `fgt.h`, `fge.h`) and extensive IR pattern coverage.
- Risks: duplicated standard-vs-INX lowering is easy to diverge. There are many semantic distinctions: signaling vs quiet compares, sign-extension preservation on integer results, RV32 vs RV64 conversions, and mixed-width `fcopysign` lowering.
- Study notes: read by feature strata: load/store/move, arithmetic, compare/classify, conversions, then INX-specific variants. The `ExtInfo` arrays are the key abstraction that keeps repeated defs manageable.
