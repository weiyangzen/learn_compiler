# Research: sources/rust-clippy/clippy_lints/src/entry.rs

**Purpose:** Implements `MAP_ENTRY`, detecting `contains_key` followed by `insert` on `HashMap` or `BTreeMap` and suggesting the Entry API when safe.

**Important APIs/Data Structures:** `MapType` identifies HashMap vs BTreeMap. `ContainsExpr` captures condition shape, map, key, negation, and syntax context. `InsertExpr`, `Edit`, `Insertion`, `InsertSearcher`, and `InsertSearchResults` model insert discovery and rewrite fragments.

**Control Flow:** `check_expr` matches `if` expressions, parses the condition as possibly negated `contains_key(&key)`, searches then/else branches for compatible inserts, and chooses an `entry`-based suggestion or a help-only diagnostic. `InsertSearcher` walks branch HIR, tracks map/key uses, tail position, closure safety, loops, locals, and mutex guard await hazards. Suggestions range from `.or_insert(_)/or_insert_with(_)` to `if let Entry::{Vacant,Occupied}` and full `match` rewrites.

**Dependencies:** Uses Clippy HIR helpers (`higher::If`, `SpanlessEq`, movement analysis, await desugaring, snippets), rustc HIR visitor APIs, type checks, diagnostic names for map methods, and guard detection for std/parking_lot locks.

**Integration Points:** Integrates with standard collection diagnostic items and Clippy's suggestion infrastructure. It avoids suggestions that would hold non-async-aware mutex guards across `.await`.

**Risks:** This is a high-risk rewrite lint. It must preserve key ownership, map side effects, insertion return values, branch control flow, and closure capture safety. Known problems include possible type inference changes in some suggestions.

**Test/Build Signals:** Tests should cover negated/non-negated contains checks, then-only and else-only insertions, both-branch insertions, key reuse for non-Copy keys, loops, closures, return-value use, map subexpression reuse, mutex guard with await, and HashMap/BTreeMap variants.
