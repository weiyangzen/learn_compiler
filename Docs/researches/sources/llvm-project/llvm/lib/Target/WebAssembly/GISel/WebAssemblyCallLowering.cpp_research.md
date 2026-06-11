# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyCallLowering.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyCallLowering.cpp`
- Purpose: GlobalISel call/return/formal-argument lowering for Wasm, translating LLVM call ABI shapes into Wasm-specific machine pseudos such as `ARGUMENT_*`, `RETURN`, and `CALL`.
- Important symbols: `callingConvSupported`, `extendOpFromFlags`, `getLLTForWasmMVT` (special-cases `externref`/`funcref` address spaces), `buildWasmArgument`, and the four main methods `canLowerReturn`, `lowerReturn`, `lowerFormalArguments`, `lowerCall`.
- Integration/risk/study notes: depends on `WebAssemblyTargetLowering`, `WebAssemblyFunctionInfo`, `WasmAddressSpaces`, and generic `CallLowering` helpers like `splitToValueTypes`/`buildCopyToRegs`; direct calls only are supported here, while indirect calls, tail calls, varargs calls, and `swiftcc` calls are rejected; split/merge logic is repeated across args and returns, so ABI changes must stay synchronized.
