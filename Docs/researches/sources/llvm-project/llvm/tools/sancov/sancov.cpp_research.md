# Research: sources/llvm-project/llvm/tools/sancov/sancov.cpp

Source group: `group-007220-eb3ae5e955df`
Grouped report: `Docs/researches/groups/group-007220-eb3ae5e955df_research.md`

## `sources/llvm-project/llvm/tools/sancov/sancov.cpp`
- Purpose: implements `sancov`, a sanitizer coverage post-processing CLI for raw `.sancov` binaries, symbolized `.symcov` JSON/YAML-ish data, and instrumented object files. It supports printing raw PCs, diff/union of raw coverage, symbolization/merge, covered/not-covered function reporting, and stats.
- Important symbols: `RawCoverage` owns binary `.sancov` parsing/writing using `FileHeader { Bitness, Magic }`; `SymbolizedCoverage` stores covered point IDs, `BinaryHash`, and `CoveragePoint` metadata; `Ignorelists` wraps default and user `SpecialCaseList` filtering; `parseArgs()` maps `Opts.inc` options into global flags and `ActionType`.
- Coverage extraction path: `findSanitizerCovFunctions()` locates sanitizer callbacks in ELF/COFF/Mach-O/XCOFF symbols/exports/stubs; `getObjectCoveragePoints()` disassembles text sections with LLVM MC APIs and records “next instruction minus architecture-specific adjustment” PCs via `getPreviousInstructionPc()`.
- Symbolization/integration: `symbolize()` hashes the target binary with SHA1, validates raw coverage is a subset of discovered coverage PCs, then resolves PCs to `DILineInfo` with `LLVMSymbolizer`; `readSymbolizeAndMergeCmdArguments()` partitions mixed CLI inputs into binaries, `.sancov`, and `.symcov`, associates coverage files with binaries via `<module>.<pid>.sancov`, symbolizes, then `merge()` prefixes IDs when combining multiple inputs.
- Output/data formats: raw `.sancov` is a magic+bitness header plus 32/64-bit address array; symbolized output is emitted via `json::OStream` with `"covered-points"`, `"binary-hash"`, and nested `"point-symbol-info"` keyed by file/function/point ID.
- Risks: many hard exits via `fail*`; raw parsing uses `reinterpret_cast` and assumes native endianness/layout; section indices are left undefined during symbolization, noted as potentially wrong for non-absolute addresses; union/diff across mixed bitness only warns and may truncate 64-bit PCs; `.symcov` reader accepts unknown top-level keys silently.
- Study notes: the most important control flow is `sancov_main()` branching by action, then the symbolize pipeline `RawCoverage::read` -> `findCoveragePointAddrs` -> `getCoveragePoints`; platform-specific code paths worth tracing are Mach-O indirect stub handling and COFF export scanning.
