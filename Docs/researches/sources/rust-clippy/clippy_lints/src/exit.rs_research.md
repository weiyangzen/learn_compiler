# Research: sources/rust-clippy/clippy_lints/src/exit.rs

**Purpose:** Implements `EXIT`, warning on `std::process::exit` calls outside a function named `main`.

**Important APIs/Data Structures:** Uses HIR `ExprKind::Call`, path resolution, diagnostic item `process_exit`, parent owner item lookup, and function item identifiers.

**Control Flow:** `check_expr` matches one-argument calls whose callee resolves to `process_exit`. It finds the parent HIR owner item and emits only if the nearest owning function item is not named `main`.

**Dependencies:** Uses Clippy symbols, rustc HIR owner APIs, and late lint diagnostics.

**Integration Points:** The name-based `main` exception avoids relying on entrypoint detection that changes under test builds and `--all-targets`.

**Risks:** Functions named `main` outside true binary entrypoints are exempt by design. Calls hidden through wrappers are not detected.

**Test/Build Signals:** Tests should cover binary `main`, helper functions, test contexts, wrapper functions, and path aliases that still resolve to diagnostic `process_exit`.
