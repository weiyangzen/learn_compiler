# Research: sources/rust/compiler/rustc_span/src/lib.rs

## Purpose
`lib.rs` is the root of `rustc_span`. It exposes span, source-position, filename, source-file, hashing, serialization, session-global, and error marker types while wiring submodules such as hygiene, source maps, symbols, definitions, editions, edit distance, and profiling.

## Important APIs/Data Structures
- `Spanned<T>`, `respan`, and `dummy_spanned` attach a `Span` to arbitrary AST-like data.
- `SessionGlobals` owns the symbol interner, span interner, metavariable span map, hygiene data, and optional `SourceMap`.
- `create_session_globals_then`, `set_session_globals_then`, `create_session_if_not_set_then`, and `with_session_globals` manage scoped TLS session state.
- `MetavarSpansMap` records macro metavariable span substitutions and freezes read spans.
- `RemapPathScopeComponents` defines where path remapping applies: macro, diagnostics, debuginfo, coverage, documentation, and object outputs.
- `RealFileName`, `FileName`, and `FileNameDisplay` represent real and virtual source names with remapped/local display policy.
- `SpanData` and re-exported `Span` represent source byte ranges with `SyntaxContext` and optional parent `LocalDefId`.
- `SpanEncoder`, `BlobDecoder`, and `SpanDecoder` define specialized serialization hooks for spans, symbols, definitions, crates, attrs, expansions, and contexts.
- `SourceFile`, `SourceFileHash`, `SourceFileLines`, `StableSourceFileId`, `MultiByteChar`, and `NormalizedPos` describe loaded source files and their metadata.
- `BytePos`, `RelativeBytePos`, `CharPos`, `Loc`, line/snippet error types, `InnerSpan`, and `ErrorGuaranteed` round out source-position and diagnostic primitives.

## Control Flow
Session creation constructs interners, a span interner, a fresh metavariable map, root hygiene data for the requested edition, and optionally a `SourceMap`. All access to these globals flows through scoped TLS, preventing accidental replacement within a thread.

Span operations fetch `SpanData` from the compact span representation, then perform location edits, context edits, macro ancestor traversal, edition checks, desugaring checks, or combination operations. Combining spans first checks matching syntax contexts, then tries macro metavariable substitutions, then falls back to a macro-produced span or the first span when contexts cannot be reconciled.

Source-file construction hashes original text, records the unnormalized length, normalizes BOM and CRLF sequences, analyzes line starts and multibyte characters, and stores both stable filename id and local crate number. Imported source files can carry compressed line-diff metadata and lazily convert to line vectors when needed.

Serialization delegates span-aware types to `SpanEncoder` or `SpanDecoder`. Plain `FileEncoder` and `MemDecoder` support only the subset that can be encoded without full metadata context and deliberately panic for context-sensitive fields such as `ExpnId`, `SyntaxContext`, `DefIndex`, or `AttrId`.

## Dependencies
- Internal modules: `source_map`, `hygiene`, `def_id`, `edition`, `edit_distance`, `span_encoding`, `symbol`, `analyze_source_file`, `fatal_error`, `profiling`, and `caching_source_map_view`.
- `rustc_data_structures` supplies locks, freeze locks, stable hashing, unordered maps, atomic refs, and outlining.
- `rustc_serialize` and `rustc_macros` provide serialization traits and derives.
- `md5`, `sha1`, `sha2`, and `blake3` implement source hashing.
- `unicode_width` drives displayed column widths for diagnostics.

## Integration Points
- `rustc_span` consumers import most public span, filename, source-file, symbol, edition, hygiene, and def-id types from this root.
- `SourceMap` uses `SourceFile`, `FileName`, position types, hashes, and errors defined here.
- `hygiene.rs` uses `SessionGlobals`, `Span`, and serialization traits from this root.
- Diagnostics rely on span formatting, source hashes, line/column conversion, `SpanSnippetError`, and `ErrorGuaranteed`.
- Metadata and incremental compilation depend on stable source-file ids, stable span hashing, and span-aware encode/decode hooks.

## Risks
- `SESSION_GLOBALS` must not be overwritten in the same thread; callers needing multiple sessions must use separate threads.
- Many span operations silently fall back when syntax contexts differ, so diagnostic precision depends on correct context propagation.
- Path remapping has privacy and reproducibility implications; using local paths in build artifacts can leak host paths.
- `SourceFile` hashes are computed before normalization, but positions use normalized text; mixing the two models incorrectly can break external source validation.
- `SourceFile::MAX_FILE_SIZE` and `BytePos` are `u32` based; overflow paths raise fatal errors.
- Compressed line diffs are lazily decoded under `FreezeLock`; mutation after freezing is intentionally prevented.
- `ErrorGuaranteed` must never be serialized; its encode/decode impls panic by design.

## Test/Build Signals
- Unit tests in this crate cover span encoding, source normalization, source-file line analysis, source-map behavior, symbols, and edit distance.
- UI diagnostic tests catch line/column, path display, source snippet, and macro-backtrace regressions.
- Incremental and metadata tests catch stable hashing, stable source-file id, and encode/decode regressions.
- Builds require nightly features such as negative impls, borrowed buffers, and rustc internal attributes enabled at the crate root.
