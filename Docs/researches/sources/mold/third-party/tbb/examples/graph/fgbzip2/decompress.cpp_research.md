# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/decompress.cpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/decompress.cpp`
- Purpose: implement the bzip2 decompression state machine, including header parsing, Huffman/MTF decoding, inverse BWT setup, and transition into run-length output.
- Important symbols: `makeMaps_d`, state-machine macros `RETURN`, `GET_BITS`, `GET_MTF_VAL`, and main entrypoint `BZ2_decompress(DState*)`.
- Dependencies/integration: uses `DState` from `bzlib_private.hpp`, Huffman decode table builder from `huffman.cpp`, and hands completed block state to the output-expansion helpers in `bzlib.cpp`.
- Integration role: counterpart to `compress.cpp`; parses stream metadata, reconstructs `tt` or `ll16`/`ll4` depending on `smallDecompress`, validates bounds, and sets up `s->state = BZ_X_OUTPUT`.
- Risks/study notes: heavily stateful and resumable, with many locals mirrored into `save_*` fields to support incremental input; extensive bounds checks reject malformed data, but readability is low because parser control flow is macro-driven; two storage modes (`FAST` vs `SMALL`) materially change memory layout and output reconstruction.
