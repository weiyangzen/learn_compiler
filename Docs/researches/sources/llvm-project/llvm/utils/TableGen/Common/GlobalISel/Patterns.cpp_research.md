# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/Patterns.cpp

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/Patterns.cpp`
- Purpose: implements the pattern object model: typed operands, C++ snippet patterns, instruction/intrinsic patterns, PatFrag definitions/uses, builtins, operand tables, and lightweight type checking.
- Important symbols/configuration: `PatternType::get` parses LLT/special operand types including `GITypeOf` and `GIVariadic`; `CXXPattern::expandCode` performs code-expansion substitution; `InstructionPattern::checkSemantics` assigns def/use roles by operand position; `OperandTypeChecker` propagates and validates named operand types; `PatFrag::checkSemantics` enforces fragment restrictions; `BuiltinPattern::KnownBuiltins` currently supports `GIReplaceReg` and `GIEraseRoot`.
- Dependencies: `Patterns.h`, `CXXPredicates`, code expansion utilities, `CodeGenInstruction`, `CodeGenIntrinsic`, debug/diagnostic support.
- Integration role: these objects are the semantic IR produced by `PatternParser` and consumed by later combiner/selector lowering. They preserve structure and typed operand relationships before conversion into matchers/actions.
- Risks: PatFrag semantics are intentionally narrow: no nested PatFrags, no `wip_match_opcode`, no builtin use inside fragments, and only one root. Special types are rejected in several contexts. Type propagation relies on consistent `StringRef` operand naming and explicit diagnostics rather than richer typing.
- Study notes: the most valuable path is `InstructionOperand` -> `InstructionPattern` -> `OperandTable` -> `PatFrag`/`PatFragPattern`. That is the bridge from parsed syntax to reusable semantic fragments.
