# Research: sources/llvm-project/llvm/unittests/Frontend/OpenMPDirectiveNameParserTest.cpp

Source group: `group-007244-73d5bacb14df`
Grouped report: `Docs/researches/groups/group-007244-73d5bacb14df_research.md`

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPDirectiveNameParserTest.cpp`
- Purpose: tests tokenization and parser-state-machine recognition of OpenMP directive names across versions/languages, including negative cases.
- Important symbols: singleton `getParser()` using `DirectiveNameParser(SourceLanguage::C | SourceLanguage::Fortran)`; helpers `tokenize`, `prepareParamName`, `isEqual`; parameterized fixtures `Tokenize`, `ParseValid`, `ParseInvalid`.
- Dependencies: `DirectiveNameParser.h`, `OMP.h`, ADT sequence helpers, `gtest`, standard stream/token utilities.
- Integration role: validates the parser automaton that consumes directive name tokens incrementally and resolves them to `omp::Directive`.
- Risks: validity is driven by `getOpenMPDirectiveName`, so parser and name tables can potentially regress together; invalid tests are representative, not exhaustive.
- Study notes: `ParseValid` iterates every directive over every supported OpenMP version, making this a useful coverage checkpoint for directive-name table evolution.
