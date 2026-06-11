# Research: sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/CMakeLists.txt

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/MCTargetDesc/CMakeLists.txt`
Builds the `LLVMXCoreDesc` MC target-description library from inst-printer, target-desc registration, and asm-info sources.

Link dependencies are `MC`, `Support`, and `XCoreInfo`, reflecting its role as the MC description layer above raw target registration but below full codegen. Integration role: packages the pieces that assemblers, disassemblers, and asm printers use.

Risk/study note: this split from `XCoreCodeGen` keeps MC tools usable without linking the full backend.
