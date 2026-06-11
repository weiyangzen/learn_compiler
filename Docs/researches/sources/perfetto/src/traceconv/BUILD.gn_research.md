# Research: sources/perfetto/src/traceconv/BUILD.gn

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/traceconv/BUILD.gn`
- Purpose: GN build graph for `traceconv` binaries, libraries, wasm target, and integration tests.
- Important configuration: `traceconv` executable is `testonly`; modular source sets split `utils`, `pprofbuilder`, `lib`, `main`, and public `traceconv_lib`; wasm build is gated by `enable_perfetto_ui`; integration tests are gated by `enable_perfetto_integration_tests`.
- Dependencies: pulls in trace descriptors, trace processor, symbolization/deobfuscation helpers, gzip/tar/protozero utilities, and optional zlib.
- Integration role: exposes both command-line and embeddable conversion functionality, plus a complete static `libpprofbuilder` for Bazel consumers.
- Study notes/risk: several features are highly build-flag-dependent, especially wasm, zlib support, and integration tests.
