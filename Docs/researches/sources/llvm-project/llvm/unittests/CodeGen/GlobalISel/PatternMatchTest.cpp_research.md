# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/PatternMatchTest.cpp

Source group: `group-007234-87311f7aa05b`
Grouped report: `Docs/researches/groups/group-007234-87311f7aa05b_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/PatternMatchTest.cpp`
- Purpose: unit-tests `llvm/CodeGen/GlobalISel/MIPatternMatch.h` against synthetic GlobalISel MIR on the `AArch64GISelMITest` fixture, validating matcher correctness rather than codegen output.
- Important symbols: `mi_match`, integer/FP constant matchers (`m_ICst`, `m_GCst`, `m_GFCst`, `m_ICstOrSplat`), opcode matchers (`m_GAdd`, `m_GMul`, `m_GSub`, `m_GPtrAdd`, `m_GICmp`, `m_GFCmp`), combinators (`m_all_of`, `m_any_of`), deferred binders (`m_DeferredReg`, `m_DeferredType`), semantic helpers (`m_Neg`, `m_Not`, `m_GAddLike`, `m_GDisjointOr`).
- Configuration/dependencies: relies on `GISelMITest.h` setup, `MachineIRBuilder` to synthesize instructions, and an AArch64 `TargetMachine`; most tests skip if `TM` is unavailable.
- Integration role: acts as regression coverage for pattern-match APIs used by GlobalISel combines/legalization/selection. It checks commutativity handling, nested pattern traversal, vector splat recognition, debug-use-sensitive matchers (`m_OneUse`, `m_OneNonDBGUse`), and type-aware matching.
- Risks: tests are dense and API-shaped, so failures may reflect matcher contract changes rather than backend bugs. Coverage is mostly positive-path on synthetic MIR; target-specific operand legality is not the focus.
- Study notes: `MachineInstrBuilder::getReg(N)` is frequently used to inspect defs/uses directly; several tests intentionally validate that matchers look through `G_CONCAT_VECTORS`, casts, and commuted compares while updating predicates via `CmpInst::getSwappedPredicate`.
