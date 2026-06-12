# Research: sources/rust-clippy/clippy_lints/src/excessive_nesting.rs

**Purpose:** Implements `EXCESSIVE_NESTING`, detecting AST blocks/items nested deeper than a configured threshold.

**Important APIs/Data Structures:** `ExcessiveNesting` stores the threshold and a `NodeSet` of nodes to lint. `NestingVisitor` is an AST visitor tracking `nest_level`.

**Control Flow:** `check_crate` runs a custom visitor when the threshold is nonzero. The visitor increments nesting for braced blocks, traits, impls, and inline loaded modules; non-inline modules reset nesting because they are separate files. Nodes beyond the threshold are recorded, then `check_block` and `check_item` emit diagnostics for recorded IDs.

**Dependencies:** Uses rustc AST visitor APIs, Clippy snippets to confirm braced block source shape, and early lint context diagnostics.

**Integration Points:** The two-phase record-then-emit design lets the normal lint pass hooks handle final diagnostic emission after custom traversal.

**Risks:** Snippet-based brace validation can skip generated or unusual spans. AST-level nesting may not align with perceived semantic complexity in all cases.

**Test/Build Signals:** Tests should cover configured threshold zero/nonzero, inline modules, out-of-line modules, impl/trait nesting, block nesting, macro-generated code, and threshold boundaries.
