# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/node_ext.rs

## Purpose
This file adds handwritten extension methods and small union types for generated AST nodes. It covers syntax-local behavior that is difficult or undesirable to generate: name text access, macro unions, path/attribute helpers, field and pattern interpretation, visibility classification, range handling, token-tree iteration, and loop-body disambiguation.

The module is intentionally shallow. Its header states that methods should perform simple tasks related to the node's own syntax, not semantic analysis.

## Important APIs/Data Structures
- Text helpers on `ast::Lifetime`, `ast::Name`, and `ast::NameRef`, including borrowed fast paths and tuple-field parsing.
- `Macro`: union of `MacroRules` and `MacroDef` implementing `AstNode`, `HasName`, and `HasAttrs`.
- `AttrKind`, plus `ast::Attr` and `ast::Meta` helpers for simple atoms, calls, paths, `cfg_attr` expansion, and parent attributes.
- Path helpers: `PathSegmentKind`, `Path::segments`, `qualifiers`, `top_path`, and keyword/type-anchor classification.
- Use-tree helpers: simple glob/path checks, parent/top traversal, inner-comment detection, comma iteration, and `remove_unnecessary_braces`.
- Item/type/pattern helpers: `StructKind`, `NameLike`, `NameOrNameRef`, `FieldKind`, `SlicePatComponents`, `TypeBoundKind`, `TypeOrConstParam`, and `VisibilityKind`.
- Range and token-tree helpers: `RangeItem for RangePat`, `TokenTreeChildren`, delimiter accessors, and generic argument/parameter filters.
- Loop helpers for `ForExpr` and `WhileExpr` that disambiguate iterable/condition from loop body when block expressions are involved.

## Control Flow
Most methods inspect immediate children, tokens, ancestors, or text ranges:
1. Cast parent/child syntax nodes through generated AST types.
2. Filter tokens by `SyntaxKind` or `T!` macro.
3. Return typed wrappers or classification enums.

Some methods do limited structural traversal. `Path::segments` walks from the first segment through nested parent paths within the original text range. `UseTreeList::remove_unnecessary_braces` edits syntax through `SyntaxEditor`, deleting braces and commas when nested lists collapse to a single non-`self` subtree. `SlicePat::components` partitions pattern children around rest/slice patterns. Loop helpers choose between the first and second block expression depending on whether the parsed body is missing.

## Dependencies
- Uses `itertools`, `smallvec`, rowan green node/token data, and `std::borrow::Cow`.
- Depends on parser `SyntaxKind`, crate token macro `T`, `SyntaxEditor`, `AstNode`, `AstToken`, support helpers, and many generated AST traits.
- Relies on the operator definitions `RangeOp` and trait `RangeItem`.

## Integration Points
- Provides convenience APIs used throughout rust-analyzer syntax, assists, hir lowering, and editing code.
- `traits.rs` relies on `Attr::kind` and `BlockExpr::may_carry_attributes`.
- `make.rs` consults `Type::needs_angles_in_path`.
- Syntax editing flows use `UseTreeList::remove_unnecessary_braces` with `SyntaxEditor`.
- Macro, name, visibility, and token-tree union helpers smooth over generated AST limitations.

## Risks
- Many methods assume generated AST nesting invariants and use `expect`, `unwrap`, or fixed ancestor indexes.
- Borrowed text fast paths assume immutable green nodes; owned greens are marked unreachable.
- `cfg_attr` handling intentionally ignores predicates and can expand multiple metas, which the file warns is often misused.
- Use-tree brace removal must respect deleted nodes in `SyntaxEditor`; incorrect checks can produce invalid imports.
- Loop and field/pattern disambiguation relies on parser recovery shapes, so parser changes can affect behavior.
- This file can become semantic by accident; helpers should remain syntax-local.

## Test/Build Signals
- Compile errors after grammar changes identify outdated generated-node assumptions.
- Assist/refactor tests involving imports, attributes, paths, patterns, visibility, token trees, and loop bodies are important behavioral signals.
- Unit tests elsewhere should cover edge cases such as `cfg_attr`, nested use braces, tuple fields, shorthand record fields, slice rest patterns, and `for`/`while` block recovery.
- Panics from `expect`/`unwrap` in syntax-tree traversal are strong signals of parser or generated AST drift.
