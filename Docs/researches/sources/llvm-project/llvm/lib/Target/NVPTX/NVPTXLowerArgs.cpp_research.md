# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerArgs.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXLowerArgs.cpp`
Purpose: central NVPTX argument-lowering logic for kernel byval parameters and param-space handling, deciding when parameters stay in `.param`, when they are converted to generic/global pointers, and when they must be copied into local memory.

Key symbols/configuration: `NVPTXLowerArgsLegacyPass`, `ArgUseChecker`, `convertToParamAS`, `createNVVMInternalAddrspaceWrap`, `copyByValParam`, `lowerKernelByValParam`, `processFunction`, plus new-PM `NVPTXCopyByValArgsPass` and `NVPTXLowerArgsPass`. `hasCvtaParam()` gates the `nvvm.ptr.param.to.gen`-style path.

Dependencies/integration: depends on `TargetPassConfig` to access `NVPTXTargetMachine`, on `NVVMProperties`/`NVVMAttributes` for kernel/grid-constant detection, on pointer-use visitor analysis, and on subtarget PTX/SM capability checks. It is required for correctness and explicitly run just before address-space inference passes.

Risks: complex pointer-use classification is conservative; escaping or potentially mutating uses trigger expensive local copies. Reprocessing avoidance (`argIsProcessed`) depends on a single-use wrapper pattern. Conditional/phi/select use handling is special-cased and can block the direct-param optimization.

Study notes: this file embodies NVPTX’s nonstandard parameter ABI rules. The important mental split is kernel byval read-only fast path vs. generic-escape path vs. forced local-copy path.
