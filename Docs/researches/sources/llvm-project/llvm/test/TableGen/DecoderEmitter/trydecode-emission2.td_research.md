# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission2.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission2.td`
Purpose: variant of the previous fallback test where both candidate instructions use incomplete custom decoders and partially overlap. Role: ensures ordering/scoping of the decode table still prefers the more specific pattern first while preserving retry behavior. Study note: this is about pattern specificity heuristics plus fallback semantics.
