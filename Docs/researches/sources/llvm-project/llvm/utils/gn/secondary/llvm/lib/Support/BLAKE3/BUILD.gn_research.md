# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Support/BLAKE3/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Support/BLAKE3/BUILD.gn`
Purpose: builds `LLVMSupportBlake3`, LLVM’s bundled BLAKE3 implementation. Key symbols/config: C sources with defines disabling AVX512/AVX2/SSE/NEON, plus a `source_set("hack")` listing optimized assembly/C files that are present but not linked into the main library. Integration: consumed by `Support`. Risks/study: GN currently forces portable implementation only; performance-sensitive users should note the disabled SIMD paths and the suspiciously named `hack` target.
