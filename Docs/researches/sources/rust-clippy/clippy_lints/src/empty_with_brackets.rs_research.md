# Research: sources/rust-clippy/clippy_lints/src/empty_with_brackets.rs

**Purpose:** Implements `EMPTY_STRUCTS_WITH_BRACKETS` and `EMPTY_ENUM_VARIANTS_WITH_BRACKETS`, warning on empty tuple/struct syntax where unit syntax could be used.

**Important APIs/Data Structures:** `EmptyWithBrackets` tracks empty tuple enum variants in an `FxIndexMap<LocalDefId, Usage>`. `Usage` records whether the variant constructor is unused, used as a function, or seen before its definition. Helpers inspect HIR expressions, patterns, call parentheses, and variant data.

**Control Flow:** `check_item` lints empty struct declarations with brackets when no cfg-hidden fields exist. `check_variant` records empty enum variants, skipping reachable tuple variants because removal changes public constructor API. `check_expr` and `check_pat` collect redundant constructor-use parentheses/braces or mark variants as genuinely used. `check_crate_post` emits diagnostics for variants still safe to change and includes redundant use-site edits when possible.

**Dependencies:** Uses rustc HIR items, variants, patterns, expressions, type queries, visibility checks, span cfg/non-whitespace helpers, and Clippy diagnostics.

**Integration Points:** State is accumulated across the crate because use sites can occur before definitions. It integrates with visibility to avoid public tuple variant API breakage.

**Risks:** The lint is cautious around cfg and public API changes. Constructor-use tracking must distinguish redundant syntax from actual function-style use; mistakes could suggest breaking edits.

**Test/Build Signals:** Tests should cover empty structs, unit variants, tuple and struct variants, public/reachable variants, use sites before definitions, pattern syntax, macro expansion, cfg-hidden fields, and multipart suggestions.
