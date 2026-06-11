# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrFP.td

Source group: `group-006591-55e6b15a8ca9`
Grouped report: `Docs/researches/groups/group-006591-55e6b15a8ca9_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrFP.td`
Purpose: defines the main SystemZ binary floating-point instruction set and selection patterns used by LLVM codegen, including moves, loads/stores, conversions, arithmetic, comparisons, FP control-register operations, and peephole patterns.

Important symbols/configuration: the file mixes raw instruction defs with pattern-based lowering. Key predicates are `FeatureVector`, `FeatureNoVectorEnhancements1`, `FeatureVectorEnhancements1`, and `FeatureFPExtension`. It distinguishes CC-setting forms from generic non-CC forms for unary ops (`LC*BR` vs `LCDFR`, `LP*BR` vs `LPDFR`, `LN*BR` vs `LNDFR`), uses compare-zero pseudos with custom inserters (`LTEBRCompare_Pseudo`, etc.), defines pseudo load/store for `FP128` (`LX`, `STX`) that split after register allocation, and encodes many direct DAG patterns for conversions and rounding modes (`any_fp_to_sint`, `any_fnearbyint`, `any_ffloor`, `any_froundeven`, etc.).

Dependencies: relies heavily on target TableGen infrastructure such as `SelectWrapper`, `CondStores`, `MVCLoadStore`, `UnaryRXPair`, `BinaryRXEAndPseudo`, `TernaryRXFAndPseudo`, `CompareRRE`, `TestRXE`, and many target-specific pattern fragments (`z_any_fadd_noreassoc`, `z_strict_fcmps`, `z_tdc`). Register classes span scalar FP (`FP16/32/64/128`), vector FP (`VR32/64/128`), and integer GPR classes.

Integration role: this file is a major part of SystemZ instruction selection for floating-point IR. It maps generic LLVM DAG nodes and constrained FP semantics onto concrete SystemZ opcodes, models feature-dependent `f128` placement, and provides pseudos/peepholes that later backend passes or post-RA splitting complete.

Risks: correctness depends on subtle semantic distinctions: whether an opcode sets `CC`, whether it may raise FP exceptions, and whether vector enhancements change the physical representation of `f128`. Several comments signal backend assumptions outside this file, especially that generic unary ops are preferred initially and `SystemZElimCompare` may later rewrite them. The pseudo-based `FP128` load/store and compare-zero lowering also mean later passes are mandatory for full materialization.

Study notes: follow three threads when reading this file: direct IR pattern lowering (`Pat<...>`), feature-conditioned `f128` handling, and pseudos that are intentionally incomplete at definition time. The rounding/conversion section is especially dense and encodes many semantic choices in immediate modifier values.
