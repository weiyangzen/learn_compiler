# Research: sources/meson/mesonbuild/ast/visitor.py

## Purpose

This file defines the base visitor framework for Meson parser AST nodes. It provides a normal semantic visitor that walks meaningful expression and statement children, plus a full visitor that also traverses syntax tokens and whitespace.

## Important APIs/Data Structures

- `AstVisitor` is the lightweight base class. `visit_default_func()` is the common hook, and node-specific `visit_*` methods call it before visiting semantic children.
- `FullAstVisitor` extends `AstVisitor` with `enter_node()` and `exit_node()` hooks and visits syntax nodes such as symbols, parentheses, brackets, commas, colons, operators, and whitespace.
- `zip_longest` is used in `FullAstVisitor.visit_ForeachClauseNode()` to interleave foreach variable names and comma tokens.

## Control Flow

Parser nodes call `accept(visitor)`, which dispatches to the matching `visit_<NodeClass>` method. In `AstVisitor`, traversal is semantic: arrays visit argument containers, binary operators visit left and right, methods visit source object, name, and args, function calls visit function name and args, assignments visit variable name and value, and block nodes visit lines.

`FullAstVisitor` wraps each node in `enter_node()` and `exit_node()` calls. It manually visits concrete syntax fields on compound nodes, including brackets, dots, parentheses, assignment operators, foreach keywords and separators, if/else/endif tokens, ternary punctuation, and argument commas/colons. `exit_node()` also visits attached whitespace when present.

## Dependencies

The file imports only typing and `zip_longest` at runtime. Parser node types from `mesonbuild.mparser` are imported under `TYPE_CHECKING`, so runtime coupling is through duck-typed node attributes and `accept()` dispatch.

## Integration Points

All AST postprocessors and printers in this subset build on these visitors. `postprocess.py` subclasses both visitor styles for metadata annotation. `printer.py` subclasses them for normalized printing, raw printing, and JSON output. `AstInterpreter.load_root_meson_file()` can accept arbitrary `AstVisitor` instances and apply them to the parsed AST.

## Risks

- New parser node classes require visitor methods here or they will fall back to default behavior and may not traverse children.
- `FullAstVisitor` assumes concrete syntax attributes exist on parser nodes; parser changes can break traversal.
- `visit_ArgumentNode()` asserts colon count equals keyword count, which can expose parser invariant violations.
- The normal visitor visits method/function names semantically, while some consumers may only expect expression arguments.

## Test/Build Signals

Signals include traversal coverage tests, AST printer/rewrite tests, and any tooling that expects comments or whitespace to survive full traversal. A regression is likely to appear as missing child visits, skipped whitespace in raw output, or assertion failures on argument keyword punctuation.
