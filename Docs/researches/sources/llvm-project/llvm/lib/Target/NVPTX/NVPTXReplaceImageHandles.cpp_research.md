# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXReplaceImageHandles.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXReplaceImageHandles.cpp`
Purpose: machine pass for older targets/interfaces that replaces texture/surface/image handle registers with concrete symbols or globals and rewrites opcodes from register-handle forms to indexed-symbol forms.

Key symbols/configuration: `NVPTXReplaceImageHandles`, `InstrsToRemove`, `processInstr`, `replaceImageHandle`, and the large opcode remapping helpers `suldRegisterToIndexOpcode`, `sustRegisterToIndexOpcode`, `texRegisterToIndexOpcode`, `samplerRegisterToIndexOpcode`, `queryRegisterToIndexOpcode`.

Dependencies/integration: depends on `NVPTXMachineFunctionInfo`, `NVPTXTargetMachine::getDrvInterface()`, `NVPTXSubtarget`, machine opcode flags (`NVPTXII::IsTexFlag`, `IsSuldMask`, `IsSustFlag`, `IsSurfTexQueryFlag`), and runs immediately after instruction selection.

Risks: heavily table-driven and brittle to opcode set changes; missing a mapping hits `llvm_unreachable`. Recursive replacement assumes handle defs are one of `LD_i64`, `texsurf_handles`, `nvvm_move_i64`, or `COPY`.

Study notes: the core semantic split is CUDA interface preserving argument param loads versus non-CUDA mode concretizing them to symbols.
