# Research: sources/mold/third-party/zstd/tests/fuzz/huf_decompress.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/huf_decompress.c`
- Purpose: crash-only fuzzer for HUF table parsing and decompression.
- Key symbols/config: randomizes X1/X2 table readers, 1X/4X decoders, and HUF flags including BMI2, optimal depth, repeat preference, and asm/fast-path disable flags.
- Dependencies/integration: uses internal/common HUF and CPU headers (`common/huf.h`, `common/cpu.h`) rather than the zstd frame API.
- Risks/study notes: this target intentionally does not verify decoded output; it exists to shake parser/decoder robustness across flag combinations and random destination sizes.
