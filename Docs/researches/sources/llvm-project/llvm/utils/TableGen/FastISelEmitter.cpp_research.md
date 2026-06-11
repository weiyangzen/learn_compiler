# Research: sources/llvm-project/llvm/utils/TableGen/FastISelEmitter.cpp

Source group: `group-007281-aceabbfa3d1b`
Grouped report: `Docs/researches/groups/group-007281-aceabbfa3d1b_research.md`

## `sources/llvm-project/llvm/utils/TableGen/FastISelEmitter.cpp`
- Purpose: extracts “simple enough” SelectionDAG patterns and emits specialized `fastEmit_*` helpers for FastISel.
- Core structures:
  - `InstructionMemo` records chosen instruction name, destination register class, optional subregister extraction info, implicit physical-register inputs, and target predicate check.
  - `ImmPredicateSet` uniques immediate predicates and assigns compact IDs.
  - `OperandsSignature` classifies operands as register / fp immediate / integer immediate-with-optional-predicate, and can print parameters, call arguments, and mangling suffixes.
  - `FastISelMap` organizes collected patterns as a nested map keyed by operand signature, opcode, input VT, and return VT, ordered by pattern complexity.
- Pattern selection logic:
  - Only handles single-instruction destination patterns with simple operand structure.
  - Rejects many cases: multi-instruction patterns, complex predicates, multi-result src patterns, unsupported operand kinds, mismatched register classes, many mangling shapes, and entries marked `FastISelShouldIgnore`.
  - Immediate operands may carry one immediate predicate; these become specialized constant-form dispatch checks.
- Emission:
  - `printImmediatePredicates` emits helper predicate functions.
  - `emitInstructionCode` emits ordered predicate checks and final `fastEmitInst_*` or `extractsubreg` calls.
  - `printFunctionDefinitions` emits layered overloads:
    - exact `(opcode, VT, RetVT, signature)` helpers
    - type-demux helpers
    - top-level signature-specific `fastEmit_*` switch dispatchers
- Dependencies/integration: relies on `CodeGenDAGPatterns`, `CodeGenInstruction`, register-class queries, `TreePredicateFn`, and TableGen pattern metadata. Backend entry is `gen-fast-isel`.
- Risks:
  - Duplicate simple-pattern predicates are fatal.
  - The supported shape set is intentionally narrow; unsupported patterns are silently skipped, so coverage depends on target pattern simplicity.
  - `OperandsSignature::OpKind` packs immediate predicate IDs into a `char`, with an assert on count.
- Study notes: understand this as a conservative pattern recognizer, not a complete selector generator; omission is normal and intentional.
