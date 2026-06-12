# Research: sources/rust/compiler/rustc_span/src/source_map/tests.rs

## Purpose
This file is the unit test coverage for `rustc_span::source_map`. It validates byte and character position lookup, span-to-line and span-to-snippet conversion, source normalization, path-prefix remapping, filename materialization under remapping scopes, point advancement, following-token lookup, and Linux-specific binary file reading behavior.

## Important APIs/Data Structures
- `SourceMap`, `SourceFile`, `FileName::Real`, `RealFileName`, and `InnerRealFileName` are the primary objects under test.
- `Span`, `BytePos`, `CharPos`, `LineInfo`, `RelativeBytePos`, and `CrateNum` model source positions and line spans.
- `FilePathMapping` and `RemapPathScopeComponents` drive path remapping, reverse remapping, and per-scope filename exposure.
- Test helpers `filename`, `init_source_map`, `init_source_map_mbc`, `span_from_selection`, `path`, `path_str`, `map_path_prefix`, and `reverse_map_prefix` make platform-sensitive assertions reusable.

## Control Flow
The early tests create small in-memory `SourceMap`s, add files, and assert lookup behavior across normal, empty, and multibyte-source files. `merge_spans` is implemented in a local `impl SourceMap` test extension and is tested for same-line rejection semantics. The normalization test creates a file with CRLF source, imports metadata into a new source file, lazily adds external source, and verifies normalized storage with the original source hash.

The path tests construct different `FilePathMapping` values and exercise forward remapping, `to_real_filename` conversion for absolute and relative paths, scope-specific path exposure, and heuristic reverse remapping. The final tests cover `next_point`, `span_followed_by`, and Linux `/proc` or `/sys` files whose `metadata().len()` is misleading.

## Dependencies
The file depends on its parent `source_map` module through `use super::*`, including source map internals such as `RealFileLoader` and file path remapping types. It also depends on standard `Path`, `PathBuf`, and filesystem APIs in the binary-file test. Windows-specific path rewriting in `path_str` keeps the same source assertions portable.

## Integration Points
These tests protect diagnostics, macro/debug-info path remapping, imported metadata source loading, UTF-8 column accounting, and source span conversion used by parser, diagnostics, and codegen consumers. The path-remapping cases are integration-sensitive because later compiler phases compare rendered path strings, not just `Path` equality.

## Risks
- Path assertions are platform-sensitive and rely on the helper rewriting Unix-like test paths into Windows paths.
- The Linux binary-file test depends on `/proc/self/cmdline` and `/sys/devices/system/cpu/kernel_max` behavior.
- `merge_spans` exists only for tests but mirrors assumptions about context equality, line boundaries, and non-overlap.
- Remapping scope behavior is easy to regress because the same `RealFileName` carries local, maybe-remapped, and embeddable variants.

## Test/Build Signals
The file is itself test coverage under `#[test]`, with one `#[cfg(target_os = "linux")]` test. Useful signals are targeted rustc_span unit tests that include `source_map::tests`, plus broader compiler test suites that exercise diagnostics and remapped paths.
