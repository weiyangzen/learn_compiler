# Research: sources/llvm-project/llvm/test/TableGen/JSON-locs.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/JSON-locs.td`
Purpose: tests `-dump-json` location tracking (`!locs`) across plain defs, `defm`, nested multiclasses, and class instances. Important symbols are `Multiclass1/2/3`, `DefM1/2/3`, `ClassInstance`; dependency is `JSON-check.py`. Integration role: verifies emitted JSON records retain source stacks in instantiation order, while classes themselves are absent from JSON. Risk/study note: location arrays are exact and line-number sensitive.
