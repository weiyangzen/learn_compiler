# Research: sources/mold/third-party/zstd/tests/fuzz/fse_read_ncount.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/fse_read_ncount.c`
- Purpose: property test for FSE normalized-count serialization/deserialization.
- Key symbols/config: random `tableLog`/`maxSymbolValue`, synthesized `ncount[]` whose weights sum to `1 << tableLog`, `FSE_writeNCount()`, and `FSE_readNCount()`.
- Dependencies/integration: uses `fse.h` directly plus fuzz helpers; adds random trailing garbage after the encoded stream to verify exact consumed size.
- Risks/study notes: correctness hinges on manually preserving the FSE normalization invariant; fixed `BYTE data[512]` is guarded by `FSE_NCountWriteBound()` assertions.
