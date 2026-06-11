# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcISelLowering.cpp

Source group: `group-006587-dfc93624ce23`
Grouped report: `Docs/researches/groups/group-006587-dfc93624ce23_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcISelLowering.cpp`
- Purpose: main SPARC `SelectionDAG` lowering implementation. It handles calling conventions, returns, formal args, call lowering, TLS/global address formation, varargs, `f128` soft/hard-quad handling, atomic lowering policy, inline-asm constraints, DAG combines, and custom pseudo expansion.
- Important symbols/configuration: `CC_Sparc_*` and `Analyze_CC_Sparc64_*` encode ABI register/stack assignment; `toCallerWindow()` maps callee `%i*` to caller `%o*`; `LowerFormalArguments_*`, `LowerCall_*`, and `LowerReturn_*` are the core ABI paths; `fixupVariableFloatArgs()` rewrites 64-bit varargs FP passing; `LowerGlobalTLSAddress()` emits TLS model-specific sequences; the constructor programs legalization via many `setOperationAction()` calls keyed by subtarget features like `is64Bit()`, `isV9()`, `isVIS3()`, `hasHardQuad()`, `usePopc()`, and `useSoftFloat()`.
- Dependencies: generated calling-conv logic from `SparcGenCallingConv.inc`; `SparcMachineFunctionInfo` for sret/varargs/global-base state; `SparcRegisterInfo`/`SparcSubtarget`; ELF relocation enums; generic LLVM DAG, calling-conv, and MachineFunction APIs.
- Integration role: this is the bridge from LLVM IR/legalized DAG nodes into SPARC-specific DAG nodes (`SPISD::*`) and ABI-correct physreg/stack usage. Its custom nodes and calling-conv choices are later matched by TableGen patterns and machine instruction lowering.
- Risks: ABI logic is full of hard-coded offsets and slots (`64`, `68`, `92`, `96`, `128`, stack bias), so 32/64-bit or endianness mistakes are easy to introduce. Several paths pack/unpack split values manually (`v2i32`, `f64`, `f128`, paired `i32` in high/low 64-bit halves), and varargs behavior differs between fixed and variadic FP arguments. Tail calls are deliberately conservative, and calls are diagnosed as unsupported when argument registers are reserved.
- Study notes: read this alongside `SparcInstr64Bit.td` for `SPselect*`, branch, and address patterns. The `f128` paths are especially important: some are instruction-based, others become ABI libcalls with explicit hidden-pointer handling.
