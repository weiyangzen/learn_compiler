# Research: sources/mold/third-party/zstd/programs/datagen.c

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/datagen.c`
- Purpose: generates deterministic compressible data for benchmarks/tests, either into memory or to stdout.
- Important symbols/configuration: `RDG_rand()` is the local PRNG; `RDG_fillLiteralDistrib()` builds the literal distribution table; `RDG_genBlock()` mixes literals and backreferences based on `matchProba`; `RDG_genBuffer()` is the memory API and `RDG_genStdout()` is the streaming API using a 32 KB rolling dictionary and 128 KB output blocks.
- Dependencies: uses `platform.h` for binary stdout mode, `mem.h` integer typedefs, and standard allocation/IO routines.
- Integration role: supplies repeatable synthetic corpora to `benchzstd.c` and likely CLI data-generation commands.
- Risks: probability handling is intentionally approximate and includes special sparse-content behavior when `matchProba >= 1.0`; comments note a memory-sanitizer false positive around literal-table initialization; API assumes caller-provided output buffers are valid and large enough.
- Study notes: this generator is modeling LZ-style locality rather than cryptographic randomness; understanding `RDG_genBlock()` is enough to understand the shape of produced data.
