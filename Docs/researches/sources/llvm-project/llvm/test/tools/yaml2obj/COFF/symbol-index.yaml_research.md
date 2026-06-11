# Research: sources/llvm-project/llvm/test/tools/yaml2obj/COFF/symbol-index.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/symbol-index.yaml`
Purpose: tests relocation symbol reference selection in `obj2yaml` round-trips. Important behavior: relocations against duplicate symbol names use `SymbolTableIndex`, while unique names use `SymbolName`; source YAML deliberately contains two `.rdata` symbols plus external `foo`. Integration role: preserves unambiguous serialization of relocations when names collide. Risk/study note: this is a format usability test as much as a correctness test.
