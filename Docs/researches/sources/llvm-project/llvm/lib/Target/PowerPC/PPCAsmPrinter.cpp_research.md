# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCAsmPrinter.cpp

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCAsmPrinter.cpp`
- Purpose: PowerPC `AsmPrinter` implementation that lowers `MachineInstr` to `MCInst`/assembly, with major ABI splits for Linux/ELF and AIX/XCOFF.
- Important symbols/configuration: `PPCAsmPrinter` owns TOC state via `MapVector<pair<const MCSymbol*, PPCMCExpr::Specifier>, MCSymbol*> TOC`, tracks AIX TLS addresses in `TLSVarsToAddressMapping`, and exposes helpers like `lookUpOrCreateTOCEntry`, `emitTlsCall`, `LowerSTACKMAP`, `LowerPATCHPOINT`, and `getAdjustedFasterLocalExpr`. Hidden flags affect AIX traceback SSP bits and AIX ifunc TOC-locality assumptions.
- Integration role: the giant `emitInstruction` switch is the real lowering hub for PowerPC pseudos: TOC loads, GOT/PLT/TLS sequences, AIX local-TLS fast paths, patchpoints/stackmaps, MFOCRF/MTOCRF fallbacks, and various PIC/PC-relative helpers. `PPCLinuxAsmPrinter` adds ELFv2 entry-point/TOC handling, GNU attributes, XRay sled emission, and `.toc`/`.got2` finalization. `PPCAIXAsmPrinter` adds XCOFF linkage, function descriptors, traceback tables, TOC-data globals, alias-at-definition handling, ctor/dtor naming, coverage/profile refs, and AIX `ifunc` emission.
- Dependencies: tightly coupled to `PPCSubtarget`, `PPCFunctionInfo`, `PPCInstrInfo`, `PPCTargetStreamer`, `MCStreamer`, ELF/XCOFF MC section types, and `TargetLoweringObjectFile*`.
- Risks: this file encodes many ABI invariants with `assert`/`report_fatal_error`; TOC/TLS/code-model logic is easy to regress because symbol specifiers differ by OS, PIC mode, and TLS model; several Linux/AIX paths must stay synchronized with other passes or runtime code (`PPCLinuxAsmPrinter::emitFunctionBodyStart`, XRay runtime, branch selector assumptions).
- Study notes: read it in layers: common printer helpers, pseudo lowering in `emitInstruction`, Linux subclass lifecycle hooks, then AIX initialization/finalization/traceback/ifunc paths.
