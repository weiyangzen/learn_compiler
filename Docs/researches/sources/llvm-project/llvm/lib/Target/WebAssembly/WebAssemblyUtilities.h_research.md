# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyUtilities.h

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyUtilities.h`
Purpose: declares shared WebAssembly backend utility functions and EH-related symbol-name constants.

Important symbols/configuration:
- Public declarations for `isChild`, `mayThrow`, `getCalleeOp`, table symbol accessors, `findCatch`, `getCopyOpcodeForRegClass`, `canLowerMultivalueReturn`, `canLowerReturn`
- Extern string constants for exception-related runtime functions
- Forward declarations for major LLVM/wasm backend types

Dependencies:
- Only directly includes `llvm/Support/CommandLine.h`

Integration role:
- Common utility header consumed across the WebAssembly backend to avoid duplicating opcode/call/EH/table logic.

Risks:
- Declares `ClangCallTerminateFn`, but this file subset does not show its definition; consumers depend on that being provided elsewhere.
- The API surface is broad and low-level; misuse can bypass more structured abstractions.

Study notes:
- The header shows which backend helpers are meant to be shared, especially around call/EH analysis and wasm table symbols.
