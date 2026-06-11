# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTargetDesc.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTargetDesc.h`
- Purpose: umbrella MC target-description header shared across the Wasm backend.
- Important symbols/configuration: declares operand types, operand target flags (`MO_GOT`, `MO_MEMORY_BASE_REL`, `MO_CATCH_BLOCK_SIG`, etc.), emitted-opcode helpers, generated register/instruction/subtarget enums, stackified-register helpers, opcode classifiers (`isConst`, `isArgument`, `isCallDirect`, `isMarker`, ...), and `GetDefaultP2Align`.
- Integration/risk/study notes: many switch-based classifier helpers must stay aligned with TableGen opcode definitions; `GetDefaultP2Align` `llvm_unreachable`s on non-memory ops, so callers must already know operand class.
