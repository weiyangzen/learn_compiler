# Research: sources/rust-clippy/clippy_lints/src/endian_bytes.rs

**Purpose:** Implements endian-specific restriction lints: `BIG_ENDIAN_BYTES`, `HOST_ENDIAN_BYTES`, and `LITTLE_ENDIAN_BYTES`.

**Important APIs/Data Structures:** `LintKind` maps between lint identity and method/function symbol names for `from_*_bytes` and `to_*_bytes`. `Prefix` distinguishes associated functions from methods.

**Control Flow:** `check_expr` matches primitive `to_*_bytes` method calls and primitive `from_*_bytes` associated function calls, then calls `maybe_lint_endian_bytes`. That helper selects the matching lint, checks which alternative endian lints are allowed at the expression, and emits contextual help: explicit endian, native endian, or allowed alternatives.

**Dependencies:** Uses rustc diagnostic symbols, type checks for primitive types, `is_lint_allowed`, and Clippy diagnostics.

**Integration Points:** The lints are designed to be enabled selectively; help text depends on which sibling endian lints are currently allowed at the site.

**Risks:** Only primitive receiver/type expressions are linted. Help assembly must stay synchronized with lint-level interactions.

**Test/Build Signals:** Tests should cover all three endian families, methods and functions, primitive-only filtering, macro suppression, and combinations of allowed/disallowed sibling lints.
