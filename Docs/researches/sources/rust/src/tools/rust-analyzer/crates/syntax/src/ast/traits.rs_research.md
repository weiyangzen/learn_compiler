# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/traits.rs

## Purpose
This file defines shared traits implemented by AST node types, mostly for common generated-node capabilities such as names, visibility, attributes, generic parameters, argument lists, module items, loop bodies, and type bounds. It also provides iterators for doc comments and attribute/doc-comment streams.

## Important APIs/Data Structures
- Common traits: `HasName`, `HasVisibility`, `HasLoopBody`, `HasArgList`, `HasModuleItem`, `HasGenericParams`, `HasGenericArgs`, `HasTypeBounds`, `HasAttrs`, and `HasDocComments`.
- `attrs_including_inner`: returns outer attributes plus inner attributes hosted by the correct inner node.
- `DocCommentIter`: iterates doc comments among direct children/tokens.
- `AttrDocCommentIter`: iterates either attributes or doc comments as `Either<ast::Attr, ast::Comment>`.
- Blanket `HasName` implementation for `Either<A, B>` when both sides have names.

## Control Flow
Most trait defaults use `support::child`, `support::children`, or `support::token` against `self.syntax()`. `HasAttrs::inner_attributes_node` uses `match_ast!` to find the syntax node that can contain inner attributes for source files, extern blocks, functions, matches, impls, traits, modules, and eligible block expressions.

Doc-comment iterators walk `children_with_tokens`, cast tokens to `ast::Comment`, and filter with `Comment::is_doc`. `AttrDocCommentIter` yields AST attribute nodes or doc-comment tokens in stream order.

## Dependencies
- Uses `either::Either`.
- Depends on crate syntax element/node/token types, token macro `T`, generated AST types, `AstChildren`, `AstNode`, `AstToken`, `support`, `match_ast`, and `SyntaxElementChildren`.
- Depends on `node_ext.rs` for `Attr::kind` and `BlockExpr::may_carry_attributes`, and on `token_ext.rs` for comment classification.

## Integration Points
- Generated AST nodes implement these traits in generated code and extension code.
- Used broadly by callers that need generic access to names, visibility, attributes, docs, generic parameters, module contents, and loop bodies.
- Attribute handling feeds diagnostics, cfg/doc processing, assists, and syntax editing.
- `syntax_factory/constructors.rs` uses these traits to locate output children for syntax mappings.

## Risks
- `inner_attributes_node` must match Rust attribute placement rules; missing a host node loses inner attributes.
- For `SourceFile`, the inner-attribute node can be the same node as the owner, so callers must avoid duplicates as documented.
- Iterator behavior only examines direct child tokens/nodes; callers expecting recursive docs or attrs need different traversal.
- Trait defaults assume conventional generated AST child structure.

## Test/Build Signals
- Attribute and doc-comment tests should verify ordering, inner/outer classification, and source-file duplication handling.
- Build failures in generated trait implementations indicate grammar/AST interface drift.
- SyntaxFactory mapping tests can reveal trait accessors returning unexpected children.
