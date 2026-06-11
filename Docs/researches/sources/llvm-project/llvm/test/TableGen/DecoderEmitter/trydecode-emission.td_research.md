# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission.td`
Purpose: tests fallback decoding when a more specific instruction has an incomplete custom decoder. `InstB` is narrower than `InstA` and has `hasCompleteDecoder = 0`. Role: ensures the decoder table uses `OPC_Scope`/fallback and emitted decoder failures set `DecodeComplete = false` so more general matches can be tried. Risk/study note: incomplete custom decoders are the key semantic knob.
