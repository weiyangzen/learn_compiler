# Research: sources/mold/third-party/zstd/tests/test-variants.sh

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/test-variants.sh`
Purpose: shell test validating that different built zstd program variants expose or omit the correct symbols and CLI features.

- Defines paths to `zstd`, `zstd-compress`, `zstd-decompress`, `zstd-nolegacy`, `zstd-dictBuilder`, `zstd-frugal`, and `zstd-nomt`.
- Uses `nm`-based helpers (`symbol_present`, `symbol_not_present`) to assert absence of compression, decompression, dictionary-builder, legacy, tracing, and benchmark symbols depending on binary flavor.
- `test_help` / `test_no_help` verify whether options like `--train` and `-b#` are supported.
- `test_compress` and `test_decompress` pipe sample data through the variants and verify with the main `zstd` test mode.
- Integration role: ABI/binary-tooling regression guard for packaged executables, not library behavior.
- Risks: depends on `nm`, shell behavior, and symbol names remaining stable across toolchains/linkers; stripped binaries could change outcomes.
- Study notes: this is valuable when build flags split the zstd CLI into reduced-feature executables.
