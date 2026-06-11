# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrSystem.td

Source group: `group-006593-ee5b811dec80`
Grouped report: `Docs/researches/groups/group-006593-ee5b811dec80_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrSystem.td`

TableGen definitions for privileged/system-level SystemZ instructions intended mainly for assembler/disassembler support rather than normal LLVM code generation. The file models PSW/control-register/storage-key/DAT/I/O/timing/system-service instructions with side-effect-heavy descriptors.

Important symbols and configuration:
- Almost all definitions use `hasSideEffects = 1`; many also declare `Defs = [CC]`, `Uses = [...]`, `mayLoad`, or `mayStore` to reflect architectural effects.
- Major categories:
  - PSW/system-mask: `EPSW`, `LPSW`, `LPSWE`, `SSM`, `STNSM`, `STOSM`
  - control and prefix registers: `LCTL/G`, `STCTL/G`, `SPX`, `STPX`
  - storage-key / real-memory / DAT: `ISKE`, `SSKE`, `IPTE`, `IDTE`, `CRDTE`, `LPTEA`, `LRA/LRAG`, `LURA/LURAG`
  - memory movement across address spaces: `MVCK`, `MVCP`, `MVCS`, `MVCOS`, `MVPG`
  - linkage/address-space control: `LASP`, `PC`, `PR`, `PT/PTI`, `BAKR`, `ESTA`
  - timing/CPU facility: `PTFF`, `SCK*`, `STCK*`, `STIDP`, `STFLE`, `QPACI`
  - I/O/channel subsystem: `CSCH`, `HSCH`, `MSCH`, `SSCH`, `TSCH`, `TPI`
  - supervisor/diagnostic/trap/system service: `SVC`, `MC`, `DIAG`, `TRACE`, `TRAP2`, `TRAP4`, `SIGP`, `SIE`
- Feature predicates gate architecture extensions, e.g. `FeatureBEAREnhancement`, `FeatureEnhancedDAT2`, `FeatureProcessorActivityInstrumentation`, `FeatureTestPendingExternalInterruption`.

Dependencies and integration:
- Uses common instruction-form multiclasses/macros defined elsewhere in the SystemZ backend.
- Not referenced by the provided C++ file for normal lowering; its main integration role is generated assembler/disassembler support and accurate opcode metadata for system instructions.

Risks and edge cases:
- Because these are mostly assembler-facing, the biggest risk is descriptor accuracy: missing side effects, wrong `Uses`/`Defs`, or bad feature predicates could enable unsafe motion or invalid assembly acceptance.
- Some instructions have zero/variable storage lengths (`STSI`, `STFLE`, etc.); correctness depends on the underlying form classes encoding them properly.
- Privileged/semi-privileged instructions are easy to overlook in generic passes; conservative metadata here is important.

Study notes:
- Read this as a catalog, not as an optimization file.
- The repeated `hasSideEffects`, `mayLoad`, `mayStore`, and explicit CC/register clobbers are the key data: they tell LLVM not to treat these like ordinary arithmetic instructions.
