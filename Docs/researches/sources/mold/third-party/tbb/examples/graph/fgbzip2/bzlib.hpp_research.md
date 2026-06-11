# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib.hpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib.hpp`
- Purpose: public C ABI for the bundled bzip2-compatible library.
- Important symbols: action/status constants (`BZ_RUN`, `BZ_FINISH`, `BZ_OK`, `BZ_DATA_ERROR`, etc.), `bz_stream`, `BZFILE`, and all exported low-level, stdio, and convenience functions.
- ABI/configuration: `extern "C"` guards, Windows-specific `BZ_API`/`BZ_EXTERN` decoration logic, optional `BZ_NO_STDIO`, and `BZ_MAX_UNUSED` for stdio buffering.
- Integration role: consumed directly by `fgbzip2.cpp`; all implementation files must conform to the types and calling conventions declared here.
- Risks/study notes: this is an ABI boundary, so layout of `bz_stream` and numeric error codes matter; header preserves legacy naming and stdio optionality rather than modern C++ wrappers.
