# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-sse42.s

Source group: `group-007142-2bfdafcd12ea`
Grouped report: `Docs/researches/groups/group-007142-2bfdafcd12ea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-sse42.s`
Purpose: regression for SSE4.2 CRC and packed-string-compare instructions plus `pcmpgtq`, focusing on the specialized string/text comparison machinery and CRC32 forms.

Important symbols/configuration: `crc32{b,w,l,q}` are tested for 32-bit and 64-bit destinations; `pcmpestri/pcmpestrm/pcmpistri/pcmpistrm` cover explicit-length vs implicit-length forms and index vs mask outputs. The `CHECK` tables show these string-compare instructions as the dominant high-cost instructions in the file.

Dependencies/integration role: validates a narrow but specialized part of the Sapphire Rapids scheduler model that users of `llvm-mca` rely on for text-processing and checksum kernels.

Risks: the packed-string instructions have unusually high uOp counts and port concentration, so backend simplifications could easily mis-model them; their memory forms also have large latency jumps. CRC ops are simple, but destination-width differences still need to print and schedule correctly.

Study notes: `crc32*` are uniform and cheap except for the standard load-form penalty; `pcmpestr*` are much heavier than `pcmpistr*`, especially in uOp count; `pcmpgtq` is just a normal packed compare and serves as a contrast point against the string instructions.
