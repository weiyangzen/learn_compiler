# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/fgbzip2.cpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/fgbzip2.cpp`
- Purpose: demonstrate graph-based file compression by chunking an input file, compressing chunks with `BZ2_bzBuffToBuffCompress`, and writing them in order, with both synchronous and `async_node`-based I/O variants.
- Important symbols: `Buffer`, `BufferMsg`, `BufferCompressor`, `IOOperations`; async orchestration via `AsyncNodeActivity`, `async_file_reader_node`, `async_file_writer_node`; top-level flows `fgCompressionAsyncNode` and `fgCompression`.
- Dependencies/integration: depends on `bzlib.hpp` for chunk compression, TBB flow graph/concurrent queue/timing, and shared CLI utility parsing.
- Integration role: this is the actual example executable built by the CMake target; it exercises the bundled codec in a flow-graph pipeline rather than exposing a reusable library API.
- Risks/study notes: compressed chunks are concatenated independently, so the output is a sequence of bzip2 streams/chunks rather than a single shared-stream compression context; `BufferCompressor` ignores the return code from `BZ2_bzBuffToBuffCompress`; the async variant leaks buffers because `writingLoop` never calls `BufferMsg::destroyBufferMsg`, unlike the synchronous writer; `AsyncNodeActivity` destructor unconditionally joins `m_fileReaderThread`, which is only safe if `submitRead` always ran.
