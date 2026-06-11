# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp`
Purpose: top-level NVPTX target-machine implementation, including target registration, pass registration, pass-pipeline construction, and NVPTX-specific IR/machine pass ordering.

Key symbols/configuration: hidden opts `disable-nvptx-load-store-vectorizer`, `disable-nvptx-ir-peephole`, `disable-nvptx-require-structured-cfg`, `nvptx-short-ptr`, `nvptx-early-byval-copy`; `LLVMInitializeNVPTXTarget`; `NVPTXTargetMachine` constructors; nested `NVPTXPassConfig`; helpers `addAddressSpaceInferencePasses`, `addStraightLineScalarOptimizationPasses`, `addIRPasses`, `addInstSelector`, `addPreRegAlloc`, `addPostRegAlloc`.

Dependencies/integration: central coordinator for nearly every file in this manifest. It wires legacy and new-PM registration, creates `NVPTXMachineFunctionInfo`, exposes TTI, and customizes disabled generic machine passes because NVPTX keeps virtual registers late.

Risks: pass ordering is correctness-sensitive, especially around `NVPTXLowerArgs`, address-space inference, unreachable workaround, and frame handling. Several hidden kill-switches indicate historical fragility or transition states.

Study notes: this file is the best roadmap for how the NVPTX backend pieces compose. The comments around disabled generic machine passes explain many downstream design choices.
