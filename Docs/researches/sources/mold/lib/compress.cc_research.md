# Research: sources/mold/lib/compress.cc

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/compress.cc`
- Purpose: multithreaded zlib and zstd compressors that shard input, compress shards independently, and concatenate results into valid streams.
- Important symbols: `Compressor`, `ZlibCompressor`, `ZstdCompressor`, `split`, `zlib_compress`, `zstd_compress`, `write_to`; shard size is 1 MiB.
- Dependencies/integration: depends on TBB parallel loops plus `zlib`/`zstd`; exposed through declarations in `lib.h`.
- Risks/study notes: compression ratio is intentionally traded for parallelism; zlib path contains a compatibility workaround for old `libbacktrace` bugs around `Z_SYNC_FLUSH`; ownership of shard buffers is manual via destructor.
