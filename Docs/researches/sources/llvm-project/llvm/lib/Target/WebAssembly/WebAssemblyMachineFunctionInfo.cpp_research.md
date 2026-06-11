# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMachineFunctionInfo.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMachineFunctionInfo.cpp`
- Purpose: implements WebAssembly-specific per-`MachineFunction` state plus shared helpers for signature/legal-value computation.
- Important symbols/config: `WebAssemblyFunctionInfo::~WebAssemblyFunctionInfo`, `clone`, `initWARegs`; helper APIs `computeLegalValueVTs`, `computeSignatureVTs`, `valTypesFromMVTs`, `signatureFromMVTs`; YAML serialization hooks.
- Dependencies/integration: uses `WebAssemblyTargetLowering`, `WebAssemblySubtarget`, `WebAssemblyUtilities`, and `ComputeValueVTs` to translate LLVM IR types into legal machine value types and Wasm signatures.
- Behavior notes: `computeSignatureVTs` handles multivalue fallback to hidden sret-style pointer params, varargs pointer slots, and Swift calling-convention extras (`swiftself`, `swifterror`, `swiftasync`) so indirect-call signatures match caller/callee.
- Risks/study notes: signature computation is central to indirect calls, imports, and MC symbol typing. Bugs here likely manifest as signature mismatches rather than local instruction failures.
