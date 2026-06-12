# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions.rs

## Purpose
This file defines the central completion accumulator and routes parsed completion contexts to specialized completion modules. It is the top-level facade for adding rendered completion items.

## Important APIs/data structures
- Public submodules cover attributes, dot access, env vars, expression paths, extern ABI/crates, fields, flyimport, function params, format strings, item lists, keywords, lifetimes, macros, modules, patterns, postfix, records, snippets, types, uses, and visibility.
- `Completions` wraps a `Vec<CompletionItem>` and converts into that vector.
- `Builder::add_to` builds and inserts a completion item.
- `Completions` methods add keywords, snippets, path resolutions, patterns, enum variants, modules, macros, functions, methods, constants, type aliases, fields, struct/union literals, tuple fields, lifetimes, labels, and suggested bindings.
- `complete_name`, `complete_name_ref`, and `complete_patterns` route high-level context kinds to specialized modules.

## Control flow
The accumulator methods usually filter visibility/stability first, then delegate rendering to `crate::render` helpers. `complete_name_ref` is the main dispatcher: path contexts trigger flyimport plus expression/type/attribute/derive/item/pattern/visibility/use completions; dot contexts trigger flyimport, dot completions, and postfix completions; record and pattern contexts go to their respective modules. `enum_variants_with_paths` adds qualified variants through `Self::Variant` inside matching enum impls and through module-found paths when a variant needs qualification.

## Dependencies
This file depends on HIR types (`ScopeDef`, `EnumVariant`, `HasAttrs`, names and symbols), `ide_db` visibility/import metadata, `syntax` AST types, completion context types, item builders, and many render modules. It is the integration point for most sibling modules under `src/completions`.

## Integration points
All specialized completers receive a mutable `Completions` and use these add methods to produce consistent items. The file enforces private-editable behavior, doc aliases, imports to add, and stability/hidden checks before items reach clients.

## Risks
Because routing is centralized, small context classification changes can suppress or duplicate whole classes of completions. Visibility and stability filtering must stay consistent between direct completions, imported completions, and pattern completions. Enum variant qualification intentionally skips trivial single-segment paths to avoid duplicates, which depends on other completion paths adding those variants.

## Test/build signals
This file has no inline tests, but almost every completion test exercises its routing and accumulator behavior. Building `ide-completion` validates the large set of module imports and render method signatures.
