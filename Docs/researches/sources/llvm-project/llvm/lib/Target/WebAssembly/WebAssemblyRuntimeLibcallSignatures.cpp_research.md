# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRuntimeLibcallSignatures.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRuntimeLibcallSignatures.cpp`
- Purpose: central table translating LLVM runtime libcalls into Wasm function signatures.
- Important symbols/config: large enum `RuntimeLibcallSignature`; table builder `RuntimeLibcallSignatureTable`; name map `StaticLibcallNameMap`; exported helpers `WebAssembly::getLibcallSignature(Subtarget, RTLIB::Libcall/StringRef, ...)`.
- Dependencies/integration: depends on `WebAssemblySubtarget` for pointer width and multivalue-return capability. Used wherever external libcall symbols need Wasm signatures, especially indirect symbol/type emission.
- Behavior notes: encodes signatures for arithmetic, FP, conversion, memory, stack protector, and return-address libcalls; many atomic-related entries are explicitly `unsupported`; multivalue-capable targets return multiple values directly, otherwise prepend a pointer param for out-results.
- Risks/study notes: this file is ABI-defining and easy to drift from actual runtime implementations. It also assumes libcall-name uniqueness per triple and notes a FIXME about mixed triples/libcall variants.
