# Research: sources/rust-clippy/clippy_lints/src/empty_drop.rs

**Purpose:** Implements `EMPTY_DROP`, warning on `Drop` impls whose `drop` body is empty.

**Important APIs/Data Structures:** Uses HIR `ItemKind::Impl`, lang item lookup for the drop trait, impl child lookup, `ImplItemKind::Fn`, `Body`, `peel_blocks`, and `ExprKind::Block`.

**Control Flow:** `check_item` matches an impl with exactly one child for the `Drop` trait. It resolves the child impl item, extracts the function body, peels wrapper blocks, and lints if the final block has no statements and no expression. The diagnostic includes a hidden suggestion to remove the impl.

**Dependencies:** Uses rustc HIR item/body APIs, `LateContext`, and Clippy diagnostics.

**Integration Points:** Relies on lang-item resolution rather than path text, so it integrates with rustc's `Drop` trait identity.

**Risks:** Impls with additional generated items or nontrivial block wrappers may be skipped. The suggestion is hidden and maybe-incorrect because empty `Drop` can be a deliberate destructuring barrier.

**Test/Build Signals:** Tests should cover empty body, comments-only body, nonempty body, trait identity, and cases where empty `Drop` affects API semantics.
