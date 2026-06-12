# Research: sources/sparse/parse.c

## Purpose
`parse.c` implements Sparse's C parser for declarations, type specifiers, attributes, statements, initializers, function bodies, labels, and parser keyword registration.

## Important APIs/Data Structures
- Public functions include `init_parser()`, `expect()`, `label_symbol()`, `check_label_usage()`, `ctype_integer()`, `typename()`, `compound_statement()`, `initializer()`, and `external_declaration()`.
- Parser state includes `function_symbol_list`, `function_computed_target_list`, and `function_computed_goto_list`.
- Keyword dispatch uses `struct symbol_op` tables for declaration specifiers, attributes, statements, modes, and top-level constructs.
- `struct decl_state` is the working declaration accumulator, carrying ctype, storage class, identifier target, cleanup attribute, forced casts, mode, and function modifiers.

## Control Flow
`init_parser()` registers typedef-like keywords and normal keywords into symbol namespaces. Declaration parsing starts with `declaration_specifiers()`, applies type modifiers and attributes, then descends through `pointer()`, `direct_declarator()`, parameter/array handling, and optional initializer parsing. Statement parsing uses keyword dispatch for `if`, loops, switch/case, goto, asm, context, range, and static assertions; otherwise it parses expression statements or compounds. Function definitions are handled by `parse_function_body()`, which opens function scope, declares arguments, parses the statement list, checks declarations, and resolves computed-goto target lists.

## Dependencies
Includes `lib.h`, `allocate.h`, `token.h`, `parse.h`, `symbol.h`, `scope.h`, `expression.h`, and `target.h`. It depends heavily on token helpers, expression parsers, symbol binding/checking, type predicates, allocator functions, scope management, and warning globals from option state.

## Integration Points
- Consumes preprocessed token streams and emits symbol lists plus statement/expression trees.
- Registers parser keywords that the preprocessor can also query for `__has_attribute`.
- Uses scope APIs to enforce block, function, label, struct, and typedef namespace behavior.
- Feeds later linearization via statement trees stored on function symbols and labels/cases stored in symbol lists.

## Risks
- The file has broad global coupling; changes to symbol namespace or modifier bits can affect many parser paths.
- Declarator parsing is order-sensitive, especially nested declarators, attributes, abstract declarators, K&R arguments, and arrays.
- Error recovery often returns the current token after diagnostics, so callers must avoid loops on bad input.
- Label-scope and computed-goto handling depends on correct function-scope setup and teardown.

## Test/Build Signals
- Parser tests should cover struct/union/enum definitions, typedefs, attributes, `_Alignas`, `typeof`, `__auto_type`, bitfields, K&R definitions, inline asm, switch/case, labels, and declaration-after-statement warnings.
- Compile signals include duplicate declarations, missing keyword identifiers, and type-check failures through called symbol/type routines.
