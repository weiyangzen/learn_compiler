# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/PatternParser.cpp

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/PatternParser.cpp`
- Purpose: parses TableGen DAG-based MIR pattern syntax into the `gi::Pattern` hierarchy used by the GlobalISel combiner/pattern machinery.
- Important symbols/configuration: `parsePatternList` handles `match`/`apply`/`pattern`-style lists; `parseInstructionPattern` recognizes instructions, intrinsics, PatFrags, and builtins; `parseWipMatchOpcodeMatcher` handles the temporary `wip_match_opcode` escape hatch; `parseInstructionPatternMIFlags` parses `(MIFlags ...)`; `parsePatFrag` uses a static cache to avoid reparsing fragment definitions.
- Dependencies: `PatternParser.h`, `Patterns.h`, `CombinerUtils.h`, `CodeGenTarget`, `CodeGenIntrinsics`, TableGen `DagInit`/`Init`/`Record`, and LLVM diagnostic helpers.
- Integration role: this is the front door from declarative TableGen syntax into typed pattern objects. It resolves intrinsic opcodes, validates operand encodings, creates anonymous names, and records seen PatFrags for later processing.
- Risks: parsing is strict and schema-sensitive; malformed operand naming or MIFlags usage immediately errors. The static `ParsedPatFrags` cache stores `nullptr` for failed parses, so subsequent attempts silently re-hit prior failure state. `wip_match_opcode` is explicitly a hack and weakens structural guarantees.
- Study notes: follow the parser in order: list parsing, instruction/patfrag parsing, operand parsing, then PatFrag parameter/alternative parsing. The error paths are part of the intended semantics.
