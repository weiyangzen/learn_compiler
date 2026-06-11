# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/compress.cpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/compress.cpp`
- Purpose: implement the non-sorting half of bzip2 compression: bitstream writing, move-to-front transform generation, Huffman table optimization, and full block emission.
- Important symbols: bitstream helpers `BZ2_bsInitWrite`, `bsW`, `bsPutUInt32`, `bsPutUChar`; transform stages `makeMaps_e`, `generateMTFValues`, `sendMTFValues`; block writer `BZ2_compressBlock`.
- Dependencies/integration: consumes sorted block state from `BZ2_blockSort`, uses Huffman helpers from `huffman.cpp`, and writes into `EState::zbits`/`numZ` defined in `bzlib_private.hpp`.
- Integration role: called by `bzlib.cpp` after input has been packed into a block; emits stream header, per-block headers, Huffman-coded payload, and trailer CRC.
- Risks/study notes: optimized fast paths are specialized for common cases (`nGroups == 6`, group size `50`) and rely on manual macro unrolling; storage aliasing is explicit and important (`arr1` reused as `ptr` and then `mtfv`, `arr2` reused for block and output bit buffer); block randomization is always emitted as disabled, but decode support remains.
