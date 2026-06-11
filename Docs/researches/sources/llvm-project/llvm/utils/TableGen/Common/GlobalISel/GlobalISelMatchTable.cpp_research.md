# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTable.cpp

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTable.cpp`
Purpose: implements the GlobalISel match-table optimizer and emitter: it canonicalizes rule ordering, groups/switches common predicates, and serializes matchers/actions into compact byte tables.

Important symbols/configuration:
- `emitEncodingMacrosDef/Undef` emit endian-aware byte encoding macros used by generated tables.
- `getNameForFeatureBitset` derives stable C++ names for feature-bitset constants.
- `optimizeRules<GroupMatcher>` and `optimizeRuleset` greedily group rules by shared predicates, then build switch-based dispatch on opcode/type-like values.
- `MatchTableRecord` and `MatchTable` handle low-level serialized table emission, labels, comments, ULEB128/int encoding, and byte-count tracking.
- `LLTCodeGen` wraps `LLT` emission to enum names and constructor expressions; `KnownTypes` is a shared global registry.
- `Matcher`, `GroupMatcher`, `SwitchMatcher`, `RuleMatcher`, `InstructionMatcher`, and many `PredicateMatcher` subclasses form the match-side IR.
- `RuleMatcher::emit` is the main rule serializer: feature checks, simple predicates, recorded operands, fold-safety checks, epilogue matchers, actions, coverage, and final `Done`/reject labels.
- Renderer and action classes (`CopyRenderer`, `BuildMIAction`, `EraseInstAction`, `ReplaceRegAction`, etc.) map the action IR to table opcodes.

Dependencies:
- Depends on many declarations from `GlobalISelMatchTable.h`, `CodeGenInstruction`, `CodeGenRegisters`, LLVM support libs (`Statistic`, `Debug`, `LEB128`, `ScopedPrinter`, `raw_ostream`), and TableGen diagnostics.
- Requires target instruction ordering/opcode values from `CodeGenTarget` through `InstructionOpcodeMatcher` support.

Integration role:
- This is the core implementation behind generated GlobalISel matcher/combiner tables.
- It connects pattern-imported matcher trees to final bytecode-like tables consumed by runtime match interpreters.

Risks:
- Large amounts of behavior rely on ordering and hoistability invariants; incorrect matcher optimization can change semantics.
- Many global/static data structures exist (`KnownTypes`, opcode/type maps, rule IDs), so generation order matters.
- `SwitchMatcher` only supports a subset of predicate kinds and only root-instruction hoisting in empty groups; unsupported shapes silently skip optimization rather than widening support.
- Combiner/table action emission contains many special cases (`mutate` vs `build`, root erase fast path, coverage differences), making regressions likely when adding new opcodes/actions.

Study notes:
- Read the file in layers: byte-table emission helpers, rule grouping/optimization, matcher hierarchy, then renderer/action emission.
- `RuleMatcher::optimize()` and `InstructionMatcher::optimize()` explain why predicates get reordered before emission.
- The comments around fold safety and mutation are important: several behaviors are conservative by design rather than fully proven.
