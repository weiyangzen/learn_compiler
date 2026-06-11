# Research: sources/mold/third-party/zstd/contrib/diagnose_corruption/check_flipped_bits.c

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/diagnose_corruption/check_flipped_bits.c`
- **Purpose / symbols:** Brute-force corruption analysis tool: reads a compressed input, optionally loads dictionaries (`-d` single file or `-D` dict directory keyed by frame dict ID), then tests every bit flip and every byte substitution to see which mutations still decompress. Main symbols are `stuff_t`, `readFile()`, `readDict()`, `readDictByID()`, `test_decompress()`, `perturb_bits()`, and `perturb_bytes()`.
- **Dependencies / role / risks / notes:** Uses static-linking-only zstd APIs including `ZSTD_DCtx`, `ZSTD_DDict`, `ZSTD_getDictID_fromFrame`, `ZSTD_decompressStream`, and error-code introspection. It is a diagnostic/fuzz-adjacent tool for studying decompressor robustness and dictionary mismatches. Risks are performance and memory ownership: perturbing every byte/value is extremely expensive, `free_stuff()` forgets `perturbed`, and `assert`/`exit`-style error handling is blunt.
