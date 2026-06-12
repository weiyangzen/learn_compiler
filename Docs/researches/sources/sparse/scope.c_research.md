# Research: sources/sparse/scope.c

## Purpose
`scope.c` implements Sparse's symbol scope stack management for builtin, file, global, function, block, and label scopes.

## Important APIs/Data Structures
- Static `builtin_scope` is the root self-linked scope.
- Global scope pointers are `block_scope`, `label_scope`, `function_scope`, `file_scope`, and `global_scope`.
- Public APIs manage lifecycle and binding: `set_current_scope()`, `bind_scope()`, `rebind_scope()`, `start_file_scope()`, `end_file_scope()`, `new_file_scope()`, `start_block_scope()`, `end_block_scope()`, `start_function_scope()`, `end_function_scope()`, `start_label_scope()`, `end_label_scope()`, `is_outer_scope()`, and `is_in_scope()`.

## Control Flow
Starting a scope allocates a new `struct scope` and pushes it onto the relevant linked stack. Ending a scope pops it, walks all symbols bound to it, and removes each from its identifier's symbol chain. Function scope opens both block and label scopes; function end closes block then label scope. Label-scope end warns for unused labels unless the label was used or marked unused.

## Dependencies
Includes `lib.h`, `allocate.h`, `symbol.h`, and `scope.h`. It uses ptrlist deletion and iteration macros for scope symbol lists and diagnostics for unused-label warnings.

## Integration Points
- `parse.c` calls scope functions for files, compounds, functions, labels, loops, and switches.
- Symbol binding code stores scope membership through `bind_scope()` and `rebind_scope()`.
- Label-usage checks in the parser rely on `is_in_scope()` and the current `label_scope`.

## Risks
- `remove_symbol_scope()` assumes the symbol exists in its identifier chain; corrupted bindings can loop or dereference null.
- Scope globals make parser operations non-reentrant.
- `end_function_scope()` sets `function_scope = label_scope` after `end_label_scope()`, so callers must preserve expected ordering.
- `is_in_scope()` assumes `inner` reaches `outer` before invalid memory; malformed scope chains are unsafe.

## Test/Build Signals
- Tests should cover nested blocks, shadowing removal, typedef/file scope lifetime, label declarations, unused label warnings, function scope teardown, and label use outside statement expression scope.
