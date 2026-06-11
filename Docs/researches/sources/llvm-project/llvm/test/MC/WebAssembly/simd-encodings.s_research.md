# Research: sources/llvm-project/llvm/test/MC/WebAssembly/simd-encodings.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/simd-encodings.s`
Purpose: exhaustive opcode/encoding coverage for Wasm SIMD, relaxed SIMD, and FP16 instructions under `-no-type-check`. Important configuration is `+simd128,+relaxed-simd,+fp16`; the file enumerates loads/stores, splats, shuffles, comparisons, arithmetic, conversions, relaxed ops, and FP16 vector ops with expected bytes. Risk: enormous golden surface, so any opcode-table renumbering or printer spelling change will fan out widely. Study note: this is effectively a byte-level opcode catalog for LLVM’s Wasm SIMD assembler.
