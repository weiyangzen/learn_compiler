# Research: sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVBaseInfo.h

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVBaseInfo.h`
- Purpose: declares SPIR-V generated enums, helper query APIs, container aliases, and `getSPIRVStringOperand`.
- Key symbols: namespace enum declarations from `SPIRVGenTables.inc`, `ExtendedBuiltin`, `InstFlags`, helper APIs for mnemonic/version/capability/extension lookup, template `getSPIRVStringOperand`.
- Dependencies/integration: shared foundational header for MC and backend code needing symbolic SPIR-V metadata.
- Risks/study notes: `getSPIRVStringOperand` assumes SPIR-V string encoding in 32-bit immediate words and stops on first non-immediate or null terminator.
