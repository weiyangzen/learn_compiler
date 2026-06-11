# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64v8.1-diagno-predicate.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64v8.1-diagno-predicate.s`
- Purpose: negative feature-predicate test proving LSE-only instructions are rejected when `-mattr=-lse` overrides `armv8.1a`.
- Important symbols/config: single instruction `casa w5, w7, [x20]`; run line uses `-mattr=armv8.1a -mattr=-lse`.
- Dependencies: feature predicate resolution and diagnostic caret reporting.
- Integration role: guards against accidentally treating architecture version as implicitly enabling a disabled subfeature.
- Risks: only one instruction and one feature combination are covered.
- Study notes: the essential behavior is precedence of explicit `-lse` disablement over broader architecture enables.
