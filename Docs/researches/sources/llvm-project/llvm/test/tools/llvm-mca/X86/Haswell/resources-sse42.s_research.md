# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-sse42.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-sse42.s`
Purpose: validates SSE4.2 CRC32 variants, string/text compare instructions (`pcmpestr*`, `pcmpistr*`), and `pcmpgtq`. Important symbols are the width-specific `crc32*` forms and the especially heavy text-compare instructions, whose checks lock in large uOp counts and significant port-0/5 pressure. Dependencies are SSE4.2 instruction definitions, `llvm-mca`, FileCheck, and Haswell scheduling tables. Risks: string-compare instructions are microcoded/complex enough that small model changes could have large downstream diffs; no actual flag/result semantics are tested. Study notes: `crc32*` behaves like other simple scalar integer ops with optional load cost, while `pcmpestr*` is materially heavier than `pcmpistr*`, and `pcmpgtq` is a comparatively ordinary packed-integer compare.
