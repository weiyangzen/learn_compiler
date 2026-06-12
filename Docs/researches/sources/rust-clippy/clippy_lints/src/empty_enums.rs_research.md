# Research: sources/rust-clippy/clippy_lints/src/empty_enums.rs

**Purpose:** Implements `EMPTY_ENUMS`, suggesting `!` or a wrapper around `!` for enums with no variants.

**Important APIs/Data Structures:** Uses HIR `ItemKind::Enum`, variant lists, feature query `features().never_type()`, and `span_contains_cfg`.

**Control Flow:** `check_item` matches enum items with an empty variant list. It only emits if the `never_type` feature is enabled and the enum span does not contain conditional compilation, then attaches help describing the never type alternative.

**Dependencies:** Depends on Clippy span cfg detection, rustc HIR items, and late lint context feature access.

**Integration Points:** The lint is deliberately tied to compiler feature availability so suggestions only appear when `!` is enabled in the crate.

**Risks:** Empty enums behind cfg are skipped to avoid false positives when variants may be conditionally present. The suggestion is advisory and not a machine edit.

**Test/Build Signals:** Tests should cover feature enabled/disabled, cfg-gated variants, ordinary empty enums, and nonempty enums.
