# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/PatternParser.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/PatternParser.h`
- Purpose: declares the MIR pattern parser API and its private helpers.
- Important symbols/configuration: `PatternParser` holds `CodeGenTarget`, current diagnostic locations, and a mutable `SeenPatFrags` set; main public entrypoint is `parsePatternList`; `getSeenPatFrags()` exposes fragment dependencies discovered during parse.
- Dependencies: lightweight interface over `Patterns.h` concepts plus TableGen nodes (`DagInit`, `Init`, `StringInit`, `Record`) and `SMLoc`.
- Integration role: provides a reusable parser object for backends that need to interpret GICombine-style match/apply DAGs while preserving location context and discovered fragment usage.
- Risks: `SeenPatFrags` is mutable state on the parser instance; callers must not assume parse operations are independent if they reuse the same parser object across unrelated analyses.
- Study notes: the header makes the parser’s scope clear: it parses syntax into pattern objects, not matcher bytecode.
