# Research: sources/llvm-project/llvm/tools/llvm-cas-fuzzer/cas-fuzzer.cpp

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-cas-fuzzer/cas-fuzzer.cpp`
Purpose: fuzzes on-disk CAS corruption/validation invariants by creating a valid store, mutating storage files, reopening, and calling `validate()`. Important symbols: file mutation helpers (`applyByteMutations`, `truncateFile`, `appendGarbage`, `zeroRange`), CAS setup (`createAndPopulateCAS`), mode dispatch in `LLVMFuzzerTestOneInput`, and `exerciseCAS` for post-corruption operations. Dependencies: on-disk unified CAS/action-cache APIs, filesystem/path/memory-buffer utilities, and endian helpers from `llvm::support`. Integration role: robustness harness for persistent CAS storage format and recovery paths. Risks/study notes: it intentionally treats reopen/validate failures as acceptable but crashes as bugs; file targeting depends on current on-disk naming conventions (`index.v1`, `data.v1`, `obj.*`, `leaf.*`), so format drift changes fuzz coverage.
