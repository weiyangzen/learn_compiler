# Research: sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/FileAnalysis.cpp

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/FileAnalysis.cpp`
Purpose: disassembles supported object files, finds indirect control-flow instructions, tracks static branch targets, consults DWARF/symbolization, and validates whether a control-flow graph represents CFI-protected behavior. Important symbols: `FileAnalysis::Create`, `initialiseDisassemblyMembers`, `parseCodeSections`, `parseSectionContents`, `parseSymbolTable`, `validateCFIProtection`, `indirectCFOperandClobber`, and global option-backed `IgnoreDWARFFlag`. Dependencies: object-file APIs, MC disassembler/instruction analysis/printer stack, DWARF context, `LLVMSymbolizer`, and ELF-specific section/PLT helpers. Integration role: core machine-code analysis engine for `llvm-cfi-verify`, producing instruction metadata and CFI verdicts consumed by graph-based verification. Risks/study notes: only x86/x86_64/AArch64 are supported; executable-section filtering assumes ELF flags even though COFF headers are included; DWARF absence is treated as fatal unless explicitly ignored; indirect-instruction detection excludes returns and register-free CF ops, so classification is intentionally narrow.
