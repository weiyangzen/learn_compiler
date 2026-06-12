# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/syntax_factory.rs

## Purpose
This file defines `SyntaxFactory`, a wrapper layer over `ast::make` constructors that can optionally track syntax mappings from input nodes to generated output nodes. It separates raw construction from mapping concerns so constructor code does not need to know about `SyntaxEditor`.

## Important APIs/Data Structures
- `SyntaxFactory { mappings: Option<RefCell<SyntaxMapping>> }`.
- `SyntaxFactory::with_mappings`: creates a factory that records mappings; crate-private.
- `SyntaxFactory::without_mappings`: creates a factory with no mapping overhead; public.
- `SyntaxFactory::take`: extracts accumulated mappings, or returns a default empty mapping.
- `SyntaxFactory::mappings`: returns a mutable mapping borrow when mapping is enabled.
- `Default` uses `without_mappings`.
- The `constructors` submodule provides the actual factory methods.

## Control Flow
Construction methods in the submodule call `self.mappings()` to decide whether to build syntax mappings. This root file only controls mapping storage:
1. Factory is created with or without a `RefCell<SyntaxMapping>`.
2. Constructor wrappers optionally mutate the mapping through `RefMut`.
3. Callers retrieve accumulated mappings with `take`.

## Dependencies
- Uses `std::cell::{RefCell, RefMut}`.
- Depends on `crate::syntax_editor::SyntaxMapping`.
- Depends on the sibling `constructors` module for method implementations.

## Integration Points
- Intended for syntax-editing clients that need both generated AST fragments and mapping data for later editor operations.
- `SyntaxEditor` consumers must remember to feed mappings into the editor when applicable, as warned in the file header.
- `syntax_factory/constructors.rs` provides mapped wrappers around `make.rs`.

## Risks
- Mapping storage uses runtime borrow checking through `RefCell`; nested constructor calls during an active borrow can panic if not carefully structured.
- Forgetting to call `take` or pass mappings to `SyntaxEditor` loses source-to-generated correspondence.
- Default factories do not record mappings, so callers needing mappings must explicitly request the crate-private constructor from appropriate contexts.

## Test/Build Signals
- Unit/integration tests around syntax edits that preserve cursor ranges or annotations are key mapping signals.
- Runtime borrow panics indicate constructors held mapping borrows across nested factory calls.
- Empty mappings from a mapped construction path indicate missed `SyntaxMappingBuilder` usage in `constructors.rs`.
