# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstr64Bit.td

Source group: `group-006587-dfc93624ce23`
Grouped report: `Docs/researches/groups/group-006587-dfc93624ce23_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstr64Bit.td`
- Purpose: 64-bit SPARC v9 instruction definitions and SelectionDAG patterns.
- Important symbols/configuration: patterns for free `anyext`/`trunc`, `zext`/`sext` via `SRLri`/`SRAri`, 64-bit shifts `SLLX/SRLX/SRAX`, large-immediate materialization helpers (`HIX22`, `LOX10`, `HH22`, `HM10`), 64-bit ALU and compare patterns, `LDX/LDSW/STX`, `BPXCC`, `MOVXCC`, `MOVR`, FP register-conditional moves, `FXTO*`/`F*TOX`, 64-bit atomics (`CASXA`), `TXCC`, and `SPhi`/`SPlo` address/TLS patterns.
- Dependencies: predicates such as `Is64Bit`, `HasV9`, `HasVIS3`, `HasHardQuad`; encoding classes from `SparcInstrFormats.td`; custom SDNodes produced by lowering like `SPcmpicc`, `SPselectxcc`, `SPselectreg`, `tlsadd`, `SPhi`, and `SPlo`.
- Integration role: this file is the pattern side of the lowering contract. Many custom DAG nodes emitted in `SparcISelLowering.cpp` are expected to land here.
- Risks: immediate materialization is subtle and architecture-specific; the file documents multi-instruction worst cases for 64-bit constants. The comment `FIXME` on simm13-as-`i32` shows a known type-model mismatch. Condition-code selection is split between `%icc`, `%xcc`, and register-condition branches, so mismatched node types can select the wrong instruction family.
- Study notes: compare `LowerBR_CC`, `LowerSELECT_CC`, `makeAddress`, and `LowerGlobalTLSAddress` against the patterns here; those pairings explain most nontrivial 64-bit instruction selection.
