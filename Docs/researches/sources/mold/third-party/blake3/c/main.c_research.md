# Research: sources/mold/third-party/blake3/c/main.c

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/main.c`
- Purpose: dedicated test harness used by `make test` / CI to exercise hashing across CPU feature masks and output modes.
- Important symbols: `parse_key`, `hex_char_value`, `HASH_MODE`/`KEYED_HASH_MODE`/`DERIVE_KEY_MODE`, local `cpu_feature` enum, external `g_cpu_features` and `get_cpu_features()`. It repeatedly hashes the same buffered stdin with different forced feature masks.
- Dependencies: public API `blake3.h` plus internal `blake3_impl.h`; assumes `g_cpu_features` override exists elsewhere.
- Integration role: validates dispatch correctness by comparing outputs while progressively restricting enabled SIMD features.
- Risks: asserts input fits in 1 MiB and uses `assert` for allocation/buffer bounds, so this is intentionally non-production. The feature-mask iteration depends on undocumented semantics of `get_cpu_features` and `g_cpu_features`.
- Study notes: the loop `feature = (feature - mask) & mask` enumerates all subsets of detected features, which is the core test strategy.
