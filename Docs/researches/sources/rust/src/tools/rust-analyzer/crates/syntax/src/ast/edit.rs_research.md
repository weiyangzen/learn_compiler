# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/edit.rs

## Purpose
This file provides immutable-style AST editing helpers. It returns fresh syntax trees or edited AST wrappers rather than mutating shared immutable trees directly.

## Important APIs/Data Structures
`IndentLevel` represents indentation in four-space units and can be derived from syntax elements, nodes, or tokens. `AstNodeEdit` adds `indent_level`, `indent`, `indent_with_mapping`, `dedent`, and `reset_indent` to AST nodes. `AttrsOwnerEdit` adds `remove_attrs_and_docs`.

Specialized helpers include `IdentPat::set_pat`, `UseTree::wrap_in_tree_list_with_editor`, and the free `indent` function.

## Control Flow
Indent detection scans previous whitespace tokens for the last newline and counts following spaces divided by four. Indent and dedent clone a subtree into a `SyntaxEditor`, replace multiline whitespace tokens, and finish a new root. `set_pat` handles removing an `@ Pat`, replacing an existing pattern, inserting after an existing `@`, or inserting ` @ pat` after a name. The detached-node branch creates a local editor and returns the new root cast back to `IdentPat`.

## Dependencies
The file depends on `parser::T`, syntax node/token APIs, AST traits and makers, `SyntaxEditor`, `SyntaxMappingBuilder`, and `SyntaxFactory`.

## Integration Points
These helpers support assists, refactors, and code generation paths that need to preserve formatting and syntax mappings while constructing modified AST. `indent_with_mapping` connects edits made through `SyntaxFactory` to mapping metadata.

## Risks
Indentation assumes four-space levels and can misrepresent tabs or nonstandard formatting. Dedent uses string replacement for newline plus exact indent text, so unusual whitespace may not dedent as expected. `remove_attrs_and_docs` removes all `ATTR` and `COMMENT` children, including non-doc comments adjacent to attributes.

## Test/Build Signals
The inline `test_increase_indent` validates a match arm list indentation case. Broader signals come from assist/refactor tests that use these editing helpers and from compiling against `SyntaxEditor` APIs.
