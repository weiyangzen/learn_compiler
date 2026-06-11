# Research: sources/perfetto/python/tools/cpp_blob_emitter.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/cpp_blob_emitter.py`
Purpose: build-time utility that emits a C++ header embedding arbitrary bytes as `constexpr std::array<uint8_t, N>`.

Important symbols/configuration: derives symbol/include-guard names from output path, formats bytes in a stable style matching historical output, and optionally zlib-compresses the payload before embedding. CLI supports `--namespace`, `--symbol`, `--symbol-suffix`, `--include-guard`, `--gen-dir`, and `--compress`.

Dependencies/integration: intended for codegen pipelines that need binary blobs compiled into C++.

Risks/study notes: compressed output does not encode original uncompressed size, so consumers must know how to inflate it. `_format_byte_literal` contains a Python 2/3 compatibility branch even though this repo is otherwise Python 3 oriented.
