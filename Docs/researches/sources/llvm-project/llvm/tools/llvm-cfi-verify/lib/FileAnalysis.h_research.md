# Research: sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/FileAnalysis.h

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-cfi-verify/lib/FileAnalysis.h`
Purpose: public interface for the CFI verifier’s file-analysis engine and error type. Important symbols: `CFIProtectionStatus`, `stringCFIProtectionStatus`, `FileAnalysis::Instr`, lookup/navigation methods over instruction maps, symbolization entrypoints, and `UnsupportedDisassembly`. Dependencies: MC/object/symbolize/error infrastructure and forward declaration of `GraphResult`. Integration role: defines the data model and callable analysis surface used by the rest of `llvm-cfi-verify`. Risks/study notes: instruction storage is a `std::map<uint64_t, Instr>` with an explicit TODO about allocation cost; several methods rely on the caller providing graphs/instruction addresses from the same `FileAnalysis` instance.
