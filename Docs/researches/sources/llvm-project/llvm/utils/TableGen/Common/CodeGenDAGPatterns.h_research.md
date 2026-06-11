# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenDAGPatterns.h

Source group: `group-007276-af21de270678`
Grouped report: `Docs/researches/groups/group-007276-af21de270678_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenDAGPatterns.h`
Purpose: declarations for the DAG-pattern analysis subsystem implemented in `CodeGenDAGPatterns.cpp`.

Important symbols/configuration:
- `MachineValueTypeSet`: fixed-capacity bitset over `MVT::SimpleTy`; optimized for low-allocation set operations.
- `TypeSetByHwMode`: `InfoByHwMode<MachineValueTypeSet>` wrapper with helpers for “single concrete type”, pointer-typed queries, filtering, and validation.
- `TypeInfer`: public API for all type-merging/enforcement operations plus validation suppression support.
- `SDTypeConstraint`: discriminated union mirroring TableGen `SDTypeConstraint` classes.
- `ScopedName`, `TreePredicateFn`, `TreePredicateCall`: infrastructure for pattern-fragment predicates and captured operand naming scopes.
- `TreePatternNode`: core node representation storing result type sets, result permutation, operator-or-leaf payload, predicates, transform, children, and GISel flags provenance.
- `TreePattern`: parsed pattern wrapper with named-node map, argument list, error state, and inference engine.
- `DAGDefaultOperand`, `DAGInstruction`, `PatternToMatch`, `CodeGenDAGPatterns`: analyzed outputs for default operands, instructions, and final matchable pattern list.

Dependencies/integration role:
- Pulls in `CodeGenIntrinsics`, `SDNodeProperties`, `CodeGenTarget`, LLVM ADT containers, and TableGen `Record`.
- Defines the shared interfaces consumed by multiple TableGen backends, not just one emitter.

Risks:
- `MachineValueTypeSet::Capacity` is fixed at 512 and guarded with asserts; introducing larger `MVT` spaces requires coordinated expansion.
- Many APIs rely on invariants enforced elsewhere (`assert`-heavy), so misuse can fail only in debug builds.
- `TreePatternNode` conflates parsed syntax, inferred typing, predicate metadata, and transform metadata; mutations must preserve all four dimensions.

Study notes:
- The header gives a clean map of subsystem boundaries; use it to orient before diving into the large `.cpp`.
- Pay attention to ownership: most graph structures use `IntrusiveRefCntPtr<TreePatternNode>`, while maps are keyed by `Record *`.
