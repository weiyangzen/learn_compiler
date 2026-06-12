# Research: sources/rust-clippy/clippy_lints/src/exhaustive_items.rs

**Purpose:** Implements `EXHAUSTIVE_ENUMS` and `EXHAUSTIVE_STRUCTS`, warning on exported enums/structs that are not marked `#[non_exhaustive]`.

**Important APIs/Data Structures:** Uses HIR `ItemKind::Enum` and `ItemKind::Struct`, effective visibility, HIR attributes with `find_attr!(NonExhaustive)`, field visibility, and source indentation helpers.

**Control Flow:** `check_item` selects enum or struct lint. Structs with default fields are skipped. It emits only when the item is exported, lacks `#[non_exhaustive]`, and all struct fields are public. The suggestion inserts `#[non_exhaustive]` at the item start with matching indentation.

**Dependencies:** Uses rustc HIR item/visibility APIs, Clippy diagnostics, and `indent_of`.

**Integration Points:** A restriction lint for public API stability policy. It relies on effective visibility rather than textual `pub`.

**Risks:** Private fields already make struct construction non-exhaustive externally, so only all-public-field structs are linted. Default-field handling changes may affect struct coverage.

**Test/Build Signals:** Tests should cover exported/private items, already non-exhaustive items, structs with private/default fields, indentation, and enum vs struct diagnostics.
