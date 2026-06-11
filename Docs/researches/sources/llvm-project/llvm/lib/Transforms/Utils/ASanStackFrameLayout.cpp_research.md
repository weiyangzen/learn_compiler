# Research: sources/llvm-project/llvm/lib/Transforms/Utils/ASanStackFrameLayout.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/ASanStackFrameLayout.cpp`
- Purpose: computes AddressSanitizer stack variable layout, textual frame descriptions, and shadow-byte encodings for normal and after-scope poisoning.
- Important symbols: `ComputeASanStackFrameLayout()` sorts variables by alignment, assigns offsets, and computes redzone-padded frame size; `VarAndRedzoneSize()` encodes the redzone sizing policy; `ComputeASanStackFrameDescription()` serializes metadata; `GetShadowBytes()` and `GetShadowBytesAfterScope()` generate shadow-memory patterns.
- Configuration/constants: minimum variable alignment is forced to `16`; redzone sizing scales by object size; frame size is aligned to `MinHeaderSize`; shadow markers use ASan magic constants such as left/mid/right redzones and use-after-scope poison.
- Dependencies: uses only support/ADT utilities plus the `ASanStackVariableDescription` and `ASanStackFrameLayout` types from the header.
- Integration role: helper library code for ASan instrumentation passes/runtime metadata generation.
- Risks: layout stability matters for diagnostics and shadow correctness; the deliberate choice to stable-sort mostly by alignment avoids more aggressive packing that would hurt report readability.
- Study notes: this file is self-contained and algorithmic. The most important invariant is that shadow bytes and frame layout must agree exactly on offsets, granularity, and lifetime-poison ranges.
