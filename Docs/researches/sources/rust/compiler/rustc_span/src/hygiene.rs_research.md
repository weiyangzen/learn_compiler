# Research: sources/rust/compiler/rustc_span/src/hygiene.rs

## Purpose
`hygiene.rs` implements rustc's macro hygiene model. It tracks syntax-context mark chains, macro expansion identities, expansion metadata, transparency rules, stable expansion hashes, and encode/decode support for metadata and incremental compilation.

## Important APIs/Data Structures
- `SyntaxContext(u32)` indexes an interned chain of `(ExpnId, Transparency)` marks.
- `SyntaxContextData` stores the outer expansion, transparency, parent context, cached opaque/semi-opaque normalizations, and `$crate` resolution name.
- `ExpnId { krate, local_id }`, `LocalExpnId`, `ExpnIndex`, and `ExpnHash` identify expansion instances locally, cross-crate, and stably.
- `Transparency::{Transparent, SemiOpaque, Opaque}` controls call-site versus definition-site resolution.
- `HygieneData` is the TLS-backed global store for local and foreign expansion data, hashes, syntax contexts, and disambiguators.
- `ExpnData` stores expansion kind, parent, call site, def site, edition, macro definition id, parent module, unstable/unsafe allowances, `local_inner_macros`, debug-info collapse, and hidden-backtrace flags.
- `ExpnKind`, `MacroKind`, `AstPass`, and `DesugaringKind` classify expansions.
- `HygieneEncodeContext` and `HygieneDecodeContext` track fixed-point metadata serialization and per-crate syntax-context remapping.

## Control Flow
Session setup creates `HygieneData::new(edition)` with root expansion data and root syntax context. New local expansions are allocated through `LocalExpnId::fresh_empty`, `fresh`, or `set_expn_data`; full expansion data is stable-hashed through `update_disambiguator`, inserted into local tables, and mapped by `ExpnHash`.

Applying a mark calls `SyntaxContext::apply_mark`, which enters `HygieneData::apply_mark`. Opaque marks allocate directly. Transparent and semi-opaque marks normalize the macro call-site context, then may rebuild context marks to preserve interaction between legacy macro_rules and macros 2.0. `alloc_ctxt` interns context keys and computes cached normalized contexts recursively.

Resolution-oriented methods (`adjust`, `glob_adjust`, `reverse_glob_adjust`, `hygienic_eq`, normalization helpers) remove or reapply marks until an expansion is in the relevant ancestor scope. Backtrace-oriented methods (`walk_chain`, `walk_chain_collapsed`, `expansion_cause`, `macro_backtrace` through `Span`) follow expansion call sites back toward root.

Encoding schedules syntax contexts and expansions, then loops until no newly referenced context or expansion remains. Decoding foreign expansion ids avoids holding the hygiene lock while recursively loading metadata, then registers the decoded data.

## Dependencies
- `SessionGlobals` in `lib.rs` owns the TLS `HygieneData` lock.
- `Span`, `DUMMY_SP`, `SpanEncoder`, and `SpanDecoder` connect hygiene to source positions and metadata.
- `def_id.rs` supplies `CrateNum`, `DefId`, `LOCAL_CRATE`, `CRATE_DEF_ID`, and `StableCrateId`.
- `edition.rs` supplies `Edition` stored on root and expansion data.
- `source_map::SourceMap` is used by `SyntaxContext::in_external_macro`.
- `symbol::{Symbol, kw, sym}` names macro/desugaring kinds and `$crate`.
- `rustc_data_structures` provides stable hashing, locks, index vectors, hash maps, and fingerprints.

## Integration Points
- `Span` methods in `lib.rs` delegate context operations to this module for macro call-site, def-site, mixed-site, desugaring, and suggestion decisions.
- Macro expansion, name resolution, privacy checking, lint filtering, debuginfo, and diagnostics consume `SyntaxContext` and `ExpnData`.
- Metadata encoding/decoding calls the raw syntax-context and expansion-id functions to preserve hygiene across crate boundaries.
- `$crate` resolution is finalized by `update_dollar_crate_names`, using callbacks outside the hygiene lock to avoid nested access.
- Stable hashing of `SyntaxContext`, `ExpnId`, and `LocalExpnId` feeds incremental compilation.

## Risks
- `HygieneData` is TLS-backed and accessed through a mutable lock; nested `HygieneData::with` calls can abort, so APIs intentionally combine operations to avoid re-entry.
- Stable expansion hashes require `update_disambiguator`; identical `ExpnData` without disambiguation would violate stable-hash identity.
- `SyntaxContext` does not implement ordering to protect incremental compilation from unstable ordering assumptions.
- Foreign expansion decoding must not recursively decode while holding the hygiene lock.
- Transparency and legacy macro interaction logic is subtle; incorrect normalization can change name resolution or privacy behavior.
- `in_external_macro` has special cases for desugarings and bang macros; misclassification can suppress or emit lints incorrectly.

## Test/Build Signals
- Macro hygiene UI tests, macro_rules/macros 2.0 interaction tests, and name-resolution tests are the primary behavioral signal.
- Incremental compilation tests should catch stable-hash and disambiguator regressions.
- Metadata/cross-crate macro tests should exercise foreign expansion registration and syntax-context decoding.
- Debuginfo tests can catch `walk_chain_collapsed` and `collapse_debuginfo` behavior changes.
- Lint tests involving external macros validate `in_external_macro` classification.
