# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRuntimeLibcallSignatures.h

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRuntimeLibcallSignatures.h`
- Purpose: declares the Wasm libcall-signature query APIs.
- Important symbols/config: two overloads of `getLibcallSignature`, by `RTLIB::Libcall` and by symbol `StringRef`.
- Dependencies/integration: shared header for code that needs Wasm return/param `ValType` vectors for runtime calls.
- Risks/study notes: callers must pass empty output vectors; the implementation asserts that and may `llvm_unreachable` on unsupported or unknown names.
