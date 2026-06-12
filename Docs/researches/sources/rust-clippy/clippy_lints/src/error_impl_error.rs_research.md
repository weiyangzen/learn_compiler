# Research: sources/rust-clippy/clippy_lints/src/error_impl_error.rs

**Purpose:** Implements `ERROR_IMPL_ERROR`, warning on exported types or type aliases named `Error` that implement `std::error::Error`.

**Important APIs/Data Structures:** Uses HIR `ItemKind::TyAlias` and `ItemKind::Impl`, diagnostic item `Error`, `implements_trait`, item identifiers, and rustc visibility queries.

**Control Flow:** For type aliases named `Error`, the pass checks outside-module visibility and whether the aliased type implements `Error`. For impl items, it checks that the implemented trait is diagnostic `Error`, resolves the self type to a local item named `Error`, verifies outside-module visibility, and emits a note pointing to the impl.

**Dependencies:** Uses `clippy_utils` trait/path helpers, rustc HIR item APIs, and `Visibility`.

**Integration Points:** The helper `is_visible_outside_module` avoids linting private module-local `Error` types unless they are visible or reexported.

**Risks:** The lint is naming-policy oriented and can flag intentional module-local API style if exported. Visibility logic intentionally treats restricted-to-own-module as private.

**Test/Build Signals:** Tests should cover public/private types, restricted visibility, type aliases, direct impls, non-`Error` names, and reexported visibility.
