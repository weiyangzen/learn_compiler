# Research: sources/rust/tests/ui/use/use-self-at-end.rs

## Purpose

`sources/rust/tests/ui/use/use-self-at-end.rs` is a Rust compiler UI-test source focused on `use` resolution, imports, namespacing, and move/use diagnostics. The source anchors one regression or behavior check under `sources/rust/tests/ui/use` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `pub use crate::self;`, `pub use crate::self as crate1;`, `pub use crate::`, `pub use crate::`, `pub use self;`, `pub use self as self1;`, `pub use`, `pub use`
- traits: `pub trait Trait`
- structs: `pub struct Struct`
- enums: `pub enum Enum`
- functions: `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Trait definitions establish associated items, bounds, or method surfaces used by the test body and diagnostics.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.
- Test directives steer the compiletest harness: `@ revisions: e2015 e2018`; `@ [e2015] edition: 2015`; `@ [e2018] edition: 2018..`.

## Dependencies

- `pub use crate::self;`
- `pub use crate::self as crate1;`
- `pub use crate::{self};`
- `pub use crate::{self as crate2};`
- `pub use self;`
- `pub use self as self1;`
- `pub use {self};`
- `pub use {self as self2};`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/use`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the ``use` resolution, imports, namespacing, and move/use diagnostics` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 33 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Compiler flags/revisions are part of the contract: `e2015 e2018`; `2015`; `2018..`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ revisions: e2015 e2018`; `@ [e2015] edition: 2015`; `@ [e2018] edition: 2018..`.
- Inline `//~` annotations must continue matching the compiler diagnostics.
