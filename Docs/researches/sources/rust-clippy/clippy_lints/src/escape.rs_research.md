# Research: sources/rust-clippy/clippy_lints/src/escape.rs

**Purpose:** Implements `BOXED_LOCAL`, detecting boxed function parameters that do not need heap allocation because they never escape.

**Important APIs/Data Structures:** `BoxedLocal` stores `too_large_for_stack`. `EscapeDelegate` implements rustc `ExprUseVisitor` `Delegate`, maintaining a `HirIdSet` of candidate boxed arguments, optional trait self type, and stack-size threshold.

**Control Flow:** `check_fn` skips non-Rust ABI functions and trait impl methods. For trait definitions it records the trait `Self` type. It runs `ExprUseVisitor` over the body; `mutate` inserts boxed argument candidates, while `consume` and `borrow` remove locals that escape or are borrowed. Remaining candidates emit `BOXED_LOCAL`.

**Dependencies:** Uses rustc HIR/typeck expression-use visitor, layout queries, ABI checks, and Clippy config.

**Integration Points:** Tied to rustc borrow/use analysis rather than manual HIR scanning. It respects `too_large_for_stack` to avoid recommending stack placement for large values.

**Risks:** The delegate model is sensitive to rustc expression-use visitor semantics. It only checks arguments, skips closure arguments in a specific parent-node pattern, and has FIXME notes around `swap_remove`.

**Test/Build Signals:** Tests should cover consumed boxes, borrowed boxes, mutated parameters, trait methods, `self: Box<Self>` in traits, large boxed payloads, non-Rust ABI, and trait-object boxes.
