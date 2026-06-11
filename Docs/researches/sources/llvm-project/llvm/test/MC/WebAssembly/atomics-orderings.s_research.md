# Research: sources/llvm-project/llvm/test/MC/WebAssembly/atomics-orderings.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/atomics-orderings.s`
Positive relaxed-atomics ordering test with encoding and disassembly coverage for `seqcst` vs `acqrel`, plus behavior when the disassembler lacks explicit relaxed-atomics feature flags. Dependencies are wasm atomic ordering parser/printer, encoder, and tolerant disassembler logic. Integration role is important because it freezes both binary encoding and graceful pretty-print fallback. Study note: the file documents the policy that missing disassembler attrs suppress `seqcst` printing but still print `acqrel`.
