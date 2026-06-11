# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLowerEmscriptenEHSjLj.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLowerEmscriptenEHSjLj.cpp`
- Purpose: `ModulePass` that lowers LLVM EH, `setjmp`, and `longjmp` into either Emscripten JS-glue conventions or Wasm EH/SjLj intrinsics, depending on `WebAssembly::WasmEnableEmEH`, `WasmEnableEmSjLj`, and `WasmEnableSjLj`.
- Important symbols/config: pass class `WebAssemblyLowerEmscriptenEHSjLj`; globals `__THREW__` / `__threwValue`; imports `getTempRet0`, `setTempRet0`, `__resumeException`, `llvm_eh_typeid_for`, `emscripten_longjmp`, `__wasm_setjmp`, `__wasm_setjmp_test`, `__wasm_longjmp`; CLI allowlist `emscripten-cxx-exceptions-allowed`; per-signature wrapper cache `InvokeWrappers`; catch finder cache `FindMatchingCatches`.
- Dependencies/integration: works at IR `Module`/`Function` level using `IRBuilder`, CFG splitting utilities, dominator info, SSA repair (`SSAUpdaterBulk`), Wasm EH helpers (`WasmEHInfo`), and target machine state for TLS globals/import marking. It assumes runtime support exists at link time and relies on later backend lowering for wasm intrinsics like `wasm.catch`.
- Behavior notes: `runEHOnFunction` converts `invoke` to imported `__invoke_*` wrappers, rewrites `landingpad`, `resume`, and `llvm.eh.typeid.for`; `runSjLjOnFunction` rewrites `setjmp`, replaces `longjmp`, splits blocks, inserts dispatch/catch paths, and calls `rebuildSSA` because CFG surgery breaks dominance.
- Risks/study notes: this pass encodes many ABI/runtime contracts in string names and magic values (`__THREW__ == 1` means exception, others mean longjmp). Unsupported/fragile cases are explicitly called out: indirect `setjmp`, `setjmp` inside funclets under Wasm EH, EM_ASM with SjLj, and several hacky EH/SjLj interactions such as treating `__cxa_end_catch` as longjmpable.
