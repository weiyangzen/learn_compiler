# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetMachine.h

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetMachine.h`
Purpose: declaration of `NVPTXTargetMachine` and 32/64-bit specializations.

Key symbols/configuration: fields `is64bit`, `drvInterface`, `Subtarget`, string pool; APIs `createPassConfig`, `createMachineFunctionInfo`, `registerEarlyDefaultAliasAnalyses`, `registerPassBuilderCallbacks`, `getTargetTransformInfo`, `getPredicatedAddrSpace`, and `isMachineVerifierClean()` returning false.

Dependencies/integration: used by pass config, TTI, subtarget access, asm/object-file emission setup.

Risks: `addPassesToEmitMC` hard-disables MCJIT-style machine-code emission. `isMachineVerifierClean() == false` documents backend divergence from standard machine-verifier expectations.

Study notes: the driver interface (`CUDA` vs `NVCL`) is a key axis for later behavior such as image-handle replacement and kernel pointer assumptions.
