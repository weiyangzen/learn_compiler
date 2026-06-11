# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTypeUtilities.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTypeUtilities.h`
- Purpose: declaration of MC-level type utilities plus the `BlockType` enum used in block signatures.
- Important symbols: `BlockType::{Void,I32,I64,F32,F64,V128,Externref,Funcref,Exnref,Multivalue}`, `isRefType`, parse/stringify helpers, `regClassToValType`.
- Integration/risk/study notes: comments document the backend’s current assumptions around multivalue block emission, which matter for exception-handling lowering.
