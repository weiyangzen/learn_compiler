# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenDAGPatterns.cpp

Source group: `group-007276-af21de270678`
Grouped report: `Docs/researches/groups/group-007276-af21de270678_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenDAGPatterns.cpp`
Purpose: main implementation of LLVM TableGen DAG-pattern parsing, type inference, fragment inlining, instruction-pattern decoding, pattern canonicalization, and validation for instruction selection. It builds `CodeGenDAGPatterns` as the central analyzed view of `.td` DAG patterns.

Important symbols/configuration:
- `MachineValueTypeSet`: compact bitset-backed `MVT` set with custom iteration/printing.
- `TypeSetByHwMode`: per-hardware-mode set of possible types, with default-mode propagation, set intersection, validation, and pointer address-space tracking.
- `TypeInfer`: convergence engine for type constraints; key entrypoints are `MergeInTypeInfo`, `Enforce*`, `expandOverloads`, `forceArbitrary`, and `ValidateOnExit`.
- `TreePredicateFn`: interprets PatFrag predicate metadata (`PredicateCode`, `ImmediateCode`, load/store/atomic predicates, memory VT, address spaces, alignment, GISel-specific predicate snippets) and emits predicate code strings.
- `SDTypeConstraint::ApplyTypeConstraint`: applies TableGen SDNode type-profile constraints onto tree nodes.
- `TreePatternNode`: implements cloning, fragment substitution/inlining, implicit type acquisition, type-constraint propagation, structural comparison, match feasibility checks, and printing.
- `TreePattern`: parses DAG/TableGen initializers into trees, computes named nodes, performs repeated type inference, and reports pattern-local errors.
- `CodeGenDAGPatterns`: constructor pipeline is `ParseNodeInfo` -> transforms -> complex patterns -> pattern fragments -> default operands -> instructions -> out frags -> patterns -> variants -> HW mode expansion -> flag inference/verification.

Dependencies/integration role:
- Consumes `Record`, `DagInit`, `ListInit`, `CodeGenInstruction`, `CodeGenTarget`, `CodeGenRegisters`, `SubtargetFeatureInfo`, `CodeGenHwModes`, intrinsic metadata, and SDNode property parsing.
- Produces internal structures used by later TableGen backends to emit matcher tables and to reason about legal types, instruction flags, predicates, and DAG rewrites.
- HW-mode support is integrated deeply: type sets can carry per-mode possibilities, and `ExpandHwModeBasedTypes` explodes patterns into mode-specific variants guarded by subtarget predicate checks.

Risks:
- Type inference is iterative and stateful; contradictions become fatal through `ValidateOnExit`, so subtle backend type-profile mistakes surface late and globally.
- `forceArbitrary` is an intentional fallback for unresolved result types in multi-instruction outputs; it resolves ambiguity pragmatically, not semantically.
- Variant generation (`GenerateVariantsOf`) can multiply pattern count; code deliberately caps associative reassociation to 3 children to control explosion.
- Predicate-code generation is string-based C++ emission; malformed TableGen fields are only caught by explicit validation branches.
- Complex handling around default operands, variadic instructions, suboperands, and fragment alternatives makes operand-order bugs easy to introduce.

Study notes:
- Read this file in layers: type-set machinery -> predicate generation -> `SDTypeConstraint` -> `TreePatternNode` parsing/inference -> `CodeGenDAGPatterns` orchestration.
- `ParseOnePattern` is the key end-to-end flow for a single pattern pair.
- `InferInstructionFlags` and `VerifyInstructionFlags` connect semantic DAG properties back to instruction metadata, which is important for backend correctness.
