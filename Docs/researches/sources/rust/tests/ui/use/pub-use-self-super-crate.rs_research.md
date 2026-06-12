# Research: sources/rust/tests/ui/use/pub-use-self-super-crate.rs

## Purpose

`sources/rust/tests/ui/use/pub-use-self-super-crate.rs` is a Rust compiler UI-test source focused on `use` resolution, imports, namespacing, and move/use diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/use` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `pub use self as this;`, `pub use super as parent;`, `pub use self::super as parent2;`, `pub use super::`, `pub use self::`, `pub use crate as root;`, `pub use crate::`, `pub use super::super as root3;`
- functions: `pub fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.

## Dependencies

- `pub use self as this;`
- `pub use super as parent;`
- `pub use self::super as parent2;`
- `pub use super::{self as parent3};`
- `pub use self::{super as parent4};`
- `pub use crate as root;`
- `pub use crate::{self as root2};`
- `pub use super::super as root3;`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/use`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the ``use` resolution, imports, namespacing, and move/use diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 5 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Inline `//~` annotations must continue matching the compiler diagnostics.
