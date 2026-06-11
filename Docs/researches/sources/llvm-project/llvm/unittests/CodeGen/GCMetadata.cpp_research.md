# Research: sources/llvm-project/llvm/unittests/CodeGen/GCMetadata.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GCMetadata.cpp`
- Purpose: checks that `CollectorMetadataAnalysis` produces a `GCStrategyMap` whose map key matches each strategy’s reported GC name.
- Key symbols: `parseIR()` parses a tiny module containing `gc "shadow-stack"` and `gc "erlang"` functions; the test registers loop/function/CGSCC/module analyses with `PassBuilder`, queries `MAM.getResult<CollectorMetadataAnalysis>(*M)`, and iterates both forward and reverse.
- Dependencies/integration/risks: this is a light integration test for new-pass-manager analysis plumbing rather than GC lowering; it confirms map population and iterator behavior, but not strategy contents beyond `getName()` consistency.
