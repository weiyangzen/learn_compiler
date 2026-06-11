# Research: sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVBaseInfo.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVBaseInfo.cpp`
- Purpose: implements mnemonic/version/capability/environment/extension lookup helpers for SPIR-V symbolic operands and extended instruction metadata.
- Key symbols: lookup wrapper functions like `getSymbolicOperandMnemonic`, `getSymbolicOperandMinVersion`, `getSymbolicOperandCapabilities`, `getExtInstSetName`, `getExtInstName`, `getSpirvBuiltInIdByName`; generated tables come from `SPIRVGenTables.inc`.
- Dependencies/integration: central utility layer consumed by printer/emitter/analysis code; handles both single enumerants and bitmask-style symbolic operands.
- Risks/study notes: many functions assume table ordering/grouping, scanning forward until category/value changes; `getExtInstSetFromString` is partial and `llvm_unreachable` on unknown names.
