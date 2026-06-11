# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstruction.cpp

Source group: `group-007277-6ef8f31caa08`
Grouped report: `Docs/researches/groups/group-007277-6ef8f31caa08_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenInstruction.cpp`

- Purpose: implements TableGen-side instruction decoding for `Instruction` records, turning `(outs)/(ins)` DAGs and record fields into validated `CGIOperandList` and `CodeGenInstruction` metadata.
- Important symbols:
  - `CGIOperandList::CGIOperandList(const Record *R)`: validates `OutOperandList` root is `outs` and `InOperandList` root is `ins`; builds `OperandList`, `SubOpAliases`, `NumDefs`, `MIOperandNo`, and flags `isPredicable`, `hasOptionalDef`, `isVariadic`.
  - Operand classification branches on `RegisterOperand`, `Operand`, `variable_ops`, `RegisterClassLike`, `PointerLikeRegClass`, `unknown_class`.
  - Complex operands use `MIOperandInfo` rooted at `ops`; suboperand names are checked against that DAG and populate `SubOpNames` and per-suboperand `EncoderMethodNames`.
  - `getOperandNamed`, `findOperandNamed`, `findSubOperandAlias`, `parseOperandName`: resolve `$op` and `$op.sub` syntax, including alias names for suboperands.
  - `ParseConstraint` / `ParseConstraints`: support `@earlyclobber $op` and tied constraints of the form `$src = $dst`, enforcing def/use ordering and uniqueness.
  - `CodeGenInstruction::CodeGenInstruction`: copies a large set of instruction properties from the record, preserves tri-state unset tracking for `mayLoad`, `mayStore`, `hasSideEffects`, parses constraints, and records deprecation metadata.
  - `HasOneImplicitDefWithKnownVT`: asks `CodeGenTarget` for register VTs and returns a simple `MVT` only when uniquely resolvable.
  - `FlattenAsmStringVariants`: selects one branch from `{a|b|...}` assembly syntax, with nesting support.
  - `isOperandImpl`: probes operand DAG entries for `TypedOperand` boolean properties like `IsPointer` / `IsImmediate`.
- Dependencies: `CodeGenInstruction.h`, `CodeGenTarget.h`, `Record.h`, `Error.h`; heavily relies on `Record`/`DagInit`/`DefInit` accessors and LLVM fatal diagnostics.
- Integration role: this is the normalization/validation layer consumed by later TableGen backends and emitters; it converts declarative instruction records into stable operand numbering, constraint data, encoding hooks, and machine-property flags.
- Risks:
  - Mis-specified TableGen fields fail hard via `PrintFatalError`; this code assumes schema correctness rather than recovering.
  - Operand and suboperand names share one uniqueness namespace, so alias collisions are fatal.
  - `variable_ops` on outputs temporarily increments `NumDefs` and then decrements it at the end; consumers need to respect that convention.
  - Whole-operand references to multi-piece operands are rejected unless `AllowWholeOp` is true.
  - `FlattenAsmStringVariants` uses `assert` for unterminated variant strings rather than a fatal diagnostic.
- Study notes:
  - Read this together with the header to understand logical operand index vs flattened `MachineInstr` operand numbering.
  - The constructor is the main semantic gate for TableGen instruction operand shape; most invariants originate here.
