# Research: sources/rust/compiler/rustc_span/src/source_map.rs

## Purpose
`source_map.rs` implements the `SourceMap`, which owns the ordered set of source files for one crate and translates absolute `BytePos` values in `Span`s back to files, lines, columns, snippets, and diagnostic-oriented adjusted spans. It also abstracts file loading and applies remap-path-prefix policy.

## Important APIs/Data Structures
- `original_sp(sp, enclosing_sp)` follows macro expansion call sites to recover the original call-site span.
- `FileLoader` abstracts filesystem existence, UTF-8 file reads, binary reads, and current-directory lookup; `RealFileLoader` is the std::fs implementation.
- `monotonic::MonotonicVec<T>` stores source files without removal or swapping so indices remain stable.
- `SourceMapInputs` configures a file loader, `FilePathMapping`, source hash algorithm, and optional checksum algorithm.
- `SourceMap` stores source files behind an `RwLock`, the loader, path mapping, working directory, and hash choices.
- `SourceMapFiles` tracks ordered `Arc<SourceFile>` values and a `StableSourceFileId` lookup map.
- `FilePathMapping` stores remap prefix pairs and active remapping scopes.

## Control Flow
`SourceMap::with_inputs` records the file loader, computes the remapped working directory, and initializes empty file storage. `load_file` reads text through the loader, converts the path into a `FileName::Real`, constructs a `SourceFile`, and registers it. `load_binary_file` reads bytes without normalization, but also registers a best-effort text `SourceFile` so dep-info and spans can refer to the file.

Registering a source file assigns a start position one byte after the previous file's end position, preserving gaps even for empty files, then pushes into the monotonic vector and stable-id map. New local files deduplicate by `StableSourceFileId`; imported source files are created without local source text but with metadata line, multibyte, normalization, hash, and crate information.

Lookup operations binary-search the ordered file list with `partition_point`, convert global byte positions into local offsets, and then delegate line/column work to `SourceFile`. Snippet APIs validate that both span endpoints are in the same file, ensure external source is loaded when possible, check bounds against normalized source length, and run a caller-provided extractor.

Diagnostic span helpers extend, trim, or probe spans around previous/next text, whitespace, delimiters, first/last character, whole line, statement semicolons, or macro call sites. `FilePathMapping` applies the last matching remap prefix first and can heuristically reverse-map paths for external source loading when hashes can verify correctness.

## Dependencies
- The root `crate::*` import brings in `Span`, `SourceFile`, `FileName`, position types, remap scopes, errors, and hygiene types.
- `RealFileLoader` uses `std::fs::File`, metadata, `Read`, and `BorrowedBuf` for efficient binary reads.
- `rustc_data_structures::sync` provides `RwLock`, `ReadGuard`, `MappedReadGuard`, and `IntoDynSyncSend`.
- `UnhashMap` maps stable source-file ids to files.
- `tracing` instrumentation supports debug and trace logging.
- `fatal_error::FatalError` is raised indirectly by `new_source_file` on offset overflow.

## Integration Points
- Parser and frontend file loading use `load_file`, `new_source_file`, and `load_binary_file`.
- Diagnostics consume `span_to_string`, `span_to_diagnostic_string`, `span_to_lines`, `span_to_snippet`, indentation helpers, and span-adjustment helpers.
- Metadata loading uses `new_imported_source_file` and later `ensure_source_file_source_present` for inlined/external source.
- Hygiene and lint filtering call `is_imported` and macro call-site span helpers.
- Session globals expose an optional current `SourceMap` through `get_source_map`.
- Path remapping integrates with diagnostics, debuginfo, coverage, macro expansion, documentation, and object-output scopes.

## Risks
- `lookup_source_file_idx` assumes at least one source file and a position not before the first file; invalid positions can underflow the index calculation.
- Span snippets are only valid for single-source spans with accessible normalized UTF-8 boundaries.
- `span_extend_to_prev_char_before` and similar helpers do byte arithmetic and rely on preceding source lengths; malformed spans can return unchanged or ill-formed spans.
- Binary file loading registers UTF-8 text only when bytes parse as UTF-8; otherwise it registers an empty string for source-map presence.
- Reverse path remapping is heuristic and safe only because loaded contents are checked against stored hashes.
- Imported source files may not have available source text, so callers must handle `SourceNotAvailable`.
- The file vector must remain monotonic; removing or reordering files would invalidate stored indices.

## Test/Build Signals
- `source_map/tests.rs` should cover file registration, lookup, snippets, span extension, path mapping, and imported-source behavior.
- Diagnostic UI tests validate line/column output, snippet extraction, macro statement semicolon spans, and remapped filename display.
- Metadata tests validate imported source files, stable ids, and lazy external source loading.
- Large-file and offset-overflow paths should produce fatal errors rather than wrap byte positions.
