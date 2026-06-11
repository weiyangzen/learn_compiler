# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrVector.td

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrVector.td`
Purpose: TableGen source for a large slice of SystemZ vector ISA lowering. It defines instruction records, aliases, operand typing, feature gating, and SelectionDAG patterns for vector moves, immediates, loads/stores, permutes, integer/fp arithmetic, comparisons, string ops, NNP assist ops, packed-decimal ops, and special `i128`/`f128` support.

Important symbols/configuration:
- Heavy use of feature predicates: `FeatureVector`, `FeatureVectorEnhancements1/2/3`, `FeatureVectorPackedDecimal*`, `FeatureNNPAssist`. These gate emission by subtarget capability.
- Record families like `UnaryVRRa`, `BinaryVRRc`, `TernaryVRRe`, `StoreVRX`, etc. are the backend’s instruction schema layer; this file instantiates them for concrete mnemonics/opcodes.
- Pattern glue is extensive: `Pat`, `multiclass`, and helper classes such as `VectorExtractSubreg`, `ReplicatePeephole`, `GenericVectorOps`, `BlendVectorOps`, `BitwiseVectorOps`, `FullVectorShiftOps`, saturating truncate helpers, etc.
- Important pseudo-lowering hooks include DAG operators/intrinsics such as `z_vector_extract`, `z_vector_insert`, `z_replicate`, `z_vicmph*`, `int_s390_*`, and pseudo instructions like `SCmp128Hi`, `UCmp128Hi`, `Select128`.

Dependencies/integration role:
- Depends on the SystemZ TableGen framework defined elsewhere: register classes like `VR128`, scalar regs `GR32/GR64/FP*`, operand classes like `bdxaddr12only`, and generic instruction templates.
- Integrates SelectionDAG IR operations and SystemZ-specific intrinsics to concrete encodings and asm aliases.
- Important bridge for ABI/tooling: handles how `i128`, `f128`, scalar FP-in-vector, byte-swaps, and packed decimal map onto actual vector registers and opcodes.

Risks:
- Pattern priority is delicate. Several comments explicitly tweak `AddedComplexity` to bias one match over another; changing surrounding patterns can silently regress instruction selection.
- Feature-gated overlap is high; adding new patterns without careful predicate scoping can emit unavailable instructions on older CPUs.
- `i128` support mixes general vector ops, extract/insert logic, and pseudo compare/select operations; easy place for legalization regressions.
- Side-effect flags on divide/remainder-like ops matter for correctness and scheduling.

Study notes:
- Read by thematic blocks: moves/immediates/load-store, permutes, widening/narrowing, integer ops, comparisons, FP ops, string/decimal/NNP assists.
- The multiclasses near the middle and end explain the backend’s abstraction style better than the individual defs.
- The `i128` and scalar-FP-in-vector sections are especially useful for understanding non-obvious register-lane conventions.
