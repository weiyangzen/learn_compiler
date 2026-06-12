# Research: sources/rust/compiler/rustc_span/src/span_encoding.rs

## Purpose
This file defines the compact 8-byte `Span` representation used throughout rustc. It encodes most `SpanData` values inline and falls back to a session-global interner for spans whose length, syntax context, or parent definition cannot fit in the compact fields.

## Important APIs/Data Structures
- `Span` stores `lo_or_index: u32`, `len_with_tag_or_marker: u16`, and `ctxt_or_parent_or_marker: u16`.
- Four internal formats are represented by helper structs: `InlineCtxt`, `InlineParent`, `PartiallyInterned`, and `Interned`.
- Encoding constants include `MAX_LEN`, `MAX_CTXT`, `PARENT_TAG`, `BASE_LEN_INTERNED_MARKER`, and `CTXT_INTERNED_MARKER`.
- Public span APIs include `Span::new`, `data`, `data_untracked`, `from_expansion`, `is_dummy`, `map_ctxt`, `ctxt`, `eq_ctxt`, `with_parent`, `parent`, `to_raw_span`, and `from_raw_span`.
- `SpanInterner` stores interned `SpanData` in an `FxIndexSet`.

## Control Flow
`Span::new` canonicalizes inverted endpoints, computes length and context size, and picks the most compact format available. Small spans without parents become `InlineCtxt`; small root-context spans with a small parent become `InlineParent`; spans with a small context but non-inline position/parent data become `PartiallyInterned`; all remaining cases become fully `Interned`.

Read paths use `match_span_kind!`, a macro-expanded if/else chain that avoids enum overhead on hot span operations. `data` expands the compact form and invokes `SPAN_TRACK` when a parent is present, while `data_untracked` deliberately skips that incremental dependency. Fast context operations avoid the interner unless the span is fully interned.

## Dependencies
This file depends on `SpanData`, `BytePos`, `SyntaxContext`, `LocalDefId`, `DefIndex`, `RawSpan`, `FxIndexSet`, and `SPAN_TRACK`. It reaches the session-global span interner through `crate::with_session_globals`.

## Integration Points
`Span` is a pervasive compiler data type, so this encoding sits under parsing, diagnostics, hygiene, incremental compilation, macro expansion, and stable hashing. `to_raw_span` and `from_raw_span` integrate with stable hashing infrastructure. Parent tracking integrates with the query engine through `SPAN_TRACK`, making parented spans safe for incremental compilation.

## Risks
- The field markers and limits must remain mutually distinguishable; changing `MAX_LEN` or marker values can corrupt decoding.
- `data_untracked` is intentionally restricted to incremental internals because it can skip dependency tracking.
- Partially interned spans store the context both inline and in the interner, so callers must preserve the invariant that the interned context is not authoritative there.
- This code is hot and intentionally avoids overflow checks and enum matching; readability changes can affect performance.

## Test/Build Signals
Span behavior is indirectly exercised by nearly every compiler test. Focused signals include rustc_span unit tests, source map tests, hygiene tests, and incremental compilation tests involving parented spans.
