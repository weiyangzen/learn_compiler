# Research: sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGPatternMatchTest.cpp

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGPatternMatchTest.cpp`
- Purpose: comprehensive matcher-suite coverage for `llvm/CodeGen/SDPatternMatch.h`.
- Important symbols/config: tests VT matchers, shuffle masks, setcc/select/selectcc forms, binary/unary/ternary op matchers, intrinsic matchers, VP-aware matching via custom `VPMatchContext`, legality-aware matchers, reassociation matchers, sign/zero/all-ones predicates, optional extend/trunc matchers, and pattern combinators (`m_AnyOf`, `m_AllOf`, `m_NoneOf`).
- Dependencies: `SelectionDAGTestBase`, `SDPatternMatch`, and some intrinsic IDs from WebAssembly/X86 headers.
- Integration role: this file is the behavioral contract for DAG pattern combinators used in combines/isel code. It checks both syntactic matching and semantic helpers that consult DAG knowledge.
- Risks: breadth is high but still matcher-local; many tests depend on exact canonical DAG node forms. Any change in DAG construction or matcher interpretation can cause large fallout.
- Study notes: the tests using `sd_match(..., DAG.get(), ...)` are important because several semantic predicates (`m_Negative`, `m_NonZero`, legality, sign reasoning) require a match context, not just the node.
