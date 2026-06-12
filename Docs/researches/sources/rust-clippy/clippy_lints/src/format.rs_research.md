# Research: sources/rust-clippy/clippy_lints/src/format.rs

**Purpose:** Implements `USELESS_FORMAT`, replacing `format!` calls that construct strings without meaningful formatting.

**Important APIs/Data Structures:** `UselessFormat` stores `FormatArgsStorage`. The pass uses `root_macro_call_first_node`, `FormatArgsPiece`, `FormatOptions`, `FormatTrait`, `find_format_arg_expr`, and `Sugg`.

**Control Flow:** `check_expr` verifies the root macro is `format!` and retrieves stored format args. It handles three cases: no template/args becomes `String::new()`, a literal-only template becomes `"...".to_string()` after unescaping doubled braces, and a single default Display placeholder for `String` or `str` becomes either the original new string expression or `arg.to_string()`.

**Dependencies:** Uses Clippy macro and format-args utilities, rustc AST format structures, HIR expression/type queries, and diagnostic snippets.

**Integration Points:** Requires format argument collection from the broader Clippy infrastructure. It is specific to the diagnostic `format_macro`.

**Risks:** Source text for literal-only templates must be available. The single-placeholder optimization depends on type peeling and default formatting options to avoid changing formatting behavior.

**Test/Build Signals:** Tests should cover empty format, literal format with escaped braces, string and `&str` arguments, `to_string` or string concatenation arguments, non-Display/default placeholders, multiple args, and macro expansion spans.
