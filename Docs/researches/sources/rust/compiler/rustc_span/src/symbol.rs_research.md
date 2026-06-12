# Research: sources/rust/compiler/rustc_span/src/symbol.rs

## Purpose
This file defines rustc's interned symbol and identifier infrastructure. It predefines keywords and common symbols, provides global interning for UTF-8 and byte strings, and implements edition-aware keyword, raw-identifier, and hygiene-sensitive identifier behavior.

## Important APIs/Data Structures
- The `symbols!` macro invocation generates `kw_generated`, `sym_generated`, predefined symbol constants, and symbol indices.
- `Symbol` is an interned UTF-8 string index; `ByteSymbol` is the byte-string counterpart sharing the same interner.
- `Ident` combines a `Symbol` with a `Span`, and equality/hash use the symbol plus syntax context.
- `IdentPrinter` and `IdentPrintMode` control normal, raw identifier, and raw lifetime printing, including `$crate` conversion during AST pretty-printing.
- `MacroRulesNormalizedIdent` wraps `Ident` after `normalize_to_macro_rules`.
- `Interner` owns a locked `InternerInner` with a `DroplessArena` and `FxIndexSet<&'static [u8]>`.
- Modules `kw` and `sym` expose generated keyword and symbol constants, plus helpers such as `sym::integer`, `sym::character`, and `sym::ascii_letter_digit`.

## Control Flow
At startup/session setup, the interner is prefilled with generated symbols and optional driver extras. `Symbol::intern` and `ByteSymbol::intern` delegate to the session-global interner; `intern_inner` first probes existing byte strings, then arena-allocates and inserts new strings. `Symbol::as_str` and `ByteSymbol::as_byte_str` retrieve interned data through the global interner with lifetime extension tied to the arena's session lifetime.

Identifier construction interns names and pairs them with spans. Display formatting guesses raw identifier or raw lifetime syntax from keyword status and edition. Keyword predicates divide symbols into special identifiers, always-used keywords, always-unused keywords, edition-conditional keywords, weak keywords, and path-segment keywords.

## Dependencies
The file depends on `DroplessArena`, `FxIndexSet`, `FxHashSet`, `Lock`, stable hashing traits, `rustc_macros::symbols`, `Edition`, `Span`, `DUMMY_SP`, and `with_session_globals`. It also uses `find_best_match_for_name` for symbol suggestions and `itoa` through `sym::integer`.

## Integration Points
Symbols are central to parsing, name resolution, diagnostics, HIR, macro expansion, target feature handling, and stable hashing. `Ident` integrates syntax hygiene into otherwise string-like names. `STDLIB_STABLE_CRATES` names stable standard-library crates used by cross-crate logic.

## Risks
- Adding or reordering generated symbols can affect predefined indices and must keep predicate ranges and `used_keywords` in sync.
- The interner lifetime transmute is sound only because interners and arenas are session-long.
- `Ident::without_first_quote` can create an empty name if misused on a bare quote; debug assertions catch that case.
- Raw identifier printing is a best-effort guess because symbols do not carry the original rawness flag.

## Test/Build Signals
Direct coverage is in `symbol/tests.rs`. Broader signals include parser raw-identifier tests, macro hygiene tests, diagnostics involving keyword printing, and stable hashing or incremental tests that depend on deterministic symbol behavior.
