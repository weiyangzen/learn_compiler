# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyUtilities.cpp

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyUtilities.cpp`
Purpose: collects backend helper routines for exception/call analysis, symbol creation, catch discovery, copy opcode lookup, and multivalue return legality.

Important symbols/configuration:
- Exception-related symbol names:
  - `__cxa_begin_catch`
  - `__cxa_rethrow`
  - `_ZSt9terminatev`
  - `_Unwind_Wasm_CallPersonality`
- Helpers:
  - `isChild`
  - `mayThrow`
  - `getCalleeOp`
  - `getOrCreateFunctionTableSymbol`
  - `getOrCreateFuncrefCallTableSymbol`
  - `findCatch`
  - `getCopyOpcodeForRegClass`
  - `canLowerMultivalueReturn`
  - `canLowerReturn`

Dependencies:
- `WebAssemblyMachineFunctionInfo`, `WebAssemblyTargetMachine`, `MCContext`, `MCSymbolWasm`, `Function`
- Depends on opcode classifiers like `isCallIndirect`, `isMarker`, `isCatch`

Integration role:
- Shared utility layer for multiple backend passes and lowering code.
- Encodes wasm-specific calling/EH/table conventions and register-class-to-copy-opcode mapping.
- Determines whether multivalue returns can be emitted directly based on both subtarget feature and target-machine ABI mode.

Risks:
- `mayThrow` uses a mix of opcode checks, symbol-name special cases, and IR `doesNotThrow`; it is intentionally incomplete and can be conservative.
- `getCalleeOp` is opcode-shape dependent; new call opcodes must update this switch.
- Table symbol helpers mutate symbol properties (`function table`, `weak`, omit-from-linking-section`) based on subtarget capabilities; misconfiguration would affect object semantics.
- `findCatch` assumes catch placement immediately after labels/debug/markers in EH pads.

Study notes:
- `isChild` identifies stackified virtual-register defs by inspecting operand 0 as a defining virtual register.
- `canLowerMultivalueReturn` requires both `hasMultivalue()` and target ABI opt-in (`experimental-mv`), not feature support alone.
