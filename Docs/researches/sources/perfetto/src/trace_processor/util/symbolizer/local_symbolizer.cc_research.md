# Research: sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer.cc`
Purpose: local native symbolization stack for ELF/Mach-O binaries, build-ID indexing/finding, JSON parsing of external `llvm-symbolizer`, and `Symbolizer` implementation.

Important symbols/configuration: major helpers include ELF/Mach-O build ID extraction, `BuildIdIndex`, hand-written minimal JSON parsing (`ParseJsonString/Number/Array/Object`), path search logic (`TryPath`, `FindBinaryInRoot`, `FindKernelBinary`), `LocalBinaryIndexer`, `LocalBinaryFinder`, `LLVMSymbolizerProcess`, and `LocalSymbolizer::Symbolize`. `MaybeLocalSymbolizer` selects “find” vs “index” mode by config.

Dependencies/integration: central integration point among `elf.h`, filesystem walkers, subprocess launching, trace mapping metadata, and external `llvm-symbolizer` JSON output.

Risks/study notes: this file carries the most behavioral risk. JSON parsing is intentionally tiny and non-general. Binary parsing trusts enough file structure to mmap and walk headers manually. Kernel/perf/libunwindstack load-bias correction is heuristic. Caching in `LocalBinaryFinder` is keyed only by absolute mapping path, not by build ID, so repeated lookups for the same path with different build IDs would reuse the first cached result.
