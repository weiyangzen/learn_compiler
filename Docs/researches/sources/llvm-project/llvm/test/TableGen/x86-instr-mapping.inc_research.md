# Research: sources/llvm-project/llvm/test/TableGen/x86-instr-mapping.inc

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/TableGen/x86-instr-mapping.inc`
Purpose: checked-in golden output for X86 instruction-mapping generation. Important symbols: `X86TableEntry` (`OldOpc`, `NewOpc`, comparison helpers) plus several macro-gated static tables such as `X86CompressEVEXTable`, `X86NFTransformTable`, `X86ND2NonNDTable`, and `X86SSE2AVXTable`; `checkPredicate` adds subtarget gating for some compressed-EVEX mappings via `X86Subtarget` feature queries like `hasAVXIFMA`, `hasAVXVNNI`, and related predicates. Dependencies/integration: consumed by code compiled with the corresponding `GET_X86_*` macros; entries refer to `X86::` opcode enums generated elsewhere, so this file is part of backend opcode canonicalization/compression/transform machinery. Risks/study notes: it is auto-generated and extremely brittle to backend naming or feature-predicate changes; mismatched feature checks would silently enable bad opcode rewrites, and the table size makes manual review hard except by pattern class.
