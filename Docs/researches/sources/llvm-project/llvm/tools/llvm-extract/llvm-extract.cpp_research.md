# Research: sources/llvm-project/llvm/tools/llvm-extract/llvm-extract.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-extract/llvm-extract.cpp`
- Purpose: CLI utility that keeps or deletes selected globals/functions/basic blocks from an LLVM IR module and writes the reduced module.
- Important symbols/configuration: command-line options for named/regex-based extraction of functions, aliases, globals, and basic blocks; `Recursive` recursively includes callees; modern pass-manager setup repeatedly constructs `PassBuilder`/analysis managers to run `ExtractGVPass`, `BlockExtractorPass`, `GlobalDCEPass`, and strip passes.
- Dependencies: LLVM IR reader, IPO transforms, regex, tool-output support, and bitcode/assembly writers.
- Integration role: debugging/IR-reduction utility for isolating interesting parts of a module.
- Risks: invalid regexes print diagnostics but do not immediately exit before continuing the matching loop; the file repeats pass-manager setup boilerplate several times; deletion mode materializes every non-selected global value, which may be costly.
- Study notes: extraction is set-based via `SetVector<GlobalValue *>`, so duplicate requests collapse naturally; basic-block extraction can split one function into multiple extracted functions depending on `--bb` usage.
