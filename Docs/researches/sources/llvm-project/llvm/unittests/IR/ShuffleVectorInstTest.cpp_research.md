# Research: sources/llvm-project/llvm/unittests/IR/ShuffleVectorInstTest.cpp

Source group: `group-007250-a2196c622774`
Grouped report: `Docs/researches/groups/group-007250-a2196c622774_research.md`

## `sources/llvm-project/llvm/unittests/IR/ShuffleVectorInstTest.cpp`
Purpose: validates classification helpers on `ShuffleVectorInst` masks.

Important symbols/configuration:
- Exercises static recognizers: `isIdentityMask`, `isSelectMask`, `isReverseMask`, `isZeroEltSplatMask`, `isTransposeMask`, `isSpliceMask`, `isExtractSubvectorMask`, `isInsertSubvectorMask`, `isReplicationMask`, `isOneUseSingleSourceMask`, `isInterleaveMask`.
- Several tests capture output parameters such as splice/extract indices, replication factor, vector factor, and interleave start indexes.

Dependencies:
- Only `llvm/IR/Instructions.h`; this is a pure utility/API classification suite.

Integration role:
- These helpers are used by vector combines/lowering to recognize shuffle idioms cheaply and deterministically.
- The test suite defines expected legality and wildcard (`-1`) behavior for common mask families.

Risks:
- Semantics are encoded with exact mask/width combinations; changing wildcard acceptance or output-index conventions can ripple into backends/vector optimizers.
- `isInterleaveMask` and insert/extract helpers have richer out-parameter behavior than simple yes/no predicates, so regressions may be subtle.

Study notes:
- This file is a concise catalog of LLVM’s canonical shuffle-mask categories.
- Negative tests are important because many masks are “close” to a category but intentionally excluded.
