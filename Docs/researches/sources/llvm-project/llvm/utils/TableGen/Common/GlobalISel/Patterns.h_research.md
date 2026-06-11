# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/Patterns.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/Patterns.h`
- Purpose: declares the full GlobalISel pattern hierarchy and helper types used by parser/emitter code.
- Important symbols/configuration: `PatternType` models plain LLTs plus special operand types; `Pattern` is the base with kinds `AnyOpcode`, `CXX`, `CodeGenInstruction`, `PatFrag`, `Builtin`; `InstructionOperand` carries optional immediate/name/type plus def/use marking; `InstructionPattern` abstracts operand-bearing patterns; `OperandTable`, `MIFlagsInfo`, `OperandTypeChecker`, `PatFrag`, `PatFragPattern`, and `BuiltinPattern` provide the semantic scaffolding.
- Dependencies: LLVM ADTs, `Record`, `SMLoc`, `CodeExpansions`, `CodeGenInstruction`, and `CodeGenIntrinsic`.
- Integration role: defines the stable semantic objects used across parse, validation, code expansion, and later matcher/action lowering.
- Risks: several APIs assume prior semantic validation, especially around operand counts, `PatternType` accessors, and PatFrag root rules. `PatternType` stores data in a union-like field, so callers must respect `Kind` checks.
- Study notes: use this header as the conceptual map for the GlobalISel combiner pattern subsystem; the `.cpp` file mainly enforces the invariants declared here.
