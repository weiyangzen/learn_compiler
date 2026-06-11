# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v02.h

Source group: `group-007442-7cd19ca35b60`
Grouped report: `Docs/researches/groups/group-007442-7cd19ca35b60_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v02.h`
- Purpose: public API for decoding Zstd v0.2.x legacy frames.
- Important symbols/configuration: declares `ZSTDv02_decompress()`, `ZSTDv02_findFrameSizeInfoLegacy()`, `ZSTDv02_isError()`, opaque `ZSTDv02_Dctx`, and the streaming/DCtx functions. It exposes `ZSTDv02_magicNumber` as `0xFD2FB522`.
- Dependencies: only `<stddef.h>`; consumers interact through opaque context pointers and size-based APIs.
- Integration role: version-gated entry point for legacy dispatch code. It is the contract that lets modern callers ask specifically for v0.2 handling without exposing the embedded entropy implementations.
- Risks: header comments still contain a few stale references to `ZSTDv01_*`, which suggests copy-forward maintenance and raises the chance of documentation drift. More importantly, this header advertises `ZSTDv02_decompressDCtx()`, but that symbol is not visible in the provided implementation excerpt.
- Study notes: the API shape mirrors `zstd_v01.h`, which implies the surrounding legacy-dispatch layer can swap decoder versions with minimal call-site differences.
