# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64ec-chpe.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64ec-chpe.yaml`
Multi-document YAML fixture for CHPE/ARM64EC load-config parsing. Document 1 tests version-1 CHPE metadata with code maps, entry-point ranges, and redirections; document 2 tests version-2 extra fields like `AuxiliaryDelayloadIAT`; document 3 is a truncated-file error case. Integration is `llvm-readobj --coff-load-config`; risk is structural complexity across documents and pointer/RVA consistency.
