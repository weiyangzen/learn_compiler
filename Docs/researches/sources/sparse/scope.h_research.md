# Research: sources/sparse/scope.h

## Purpose
`scope.h` declares Sparse's scope structure, global current-scope pointers, and scope stack APIs.

## Important APIs/Data Structures
- `struct scope` contains a `struct symbol_list *symbols` list and `struct scope *next` link.
- Extern globals expose current `block_scope`, `label_scope`, `function_scope`, `file_scope`, and `global_scope`.
- `toplevel()` checks whether a scope is file or global.
- Public functions start/end file, block, function, and label scopes and bind/rebind symbols.

## Control Flow
Only the inline `toplevel()` has runtime behavior in this header. All stack mutation and cleanup control flow is implemented in `scope.c`.

## Dependencies
Forward declares `struct symbol`; `struct symbol_list` is referenced through pointers and supplied by included users or related symbol headers.

## Integration Points
- Parser and symbol-binding code include this header to manage scope boundaries.
- Later checks rely on the exported globals to decide declaration lifetime and label visibility.

## Risks
- Exposing mutable global scope pointers makes accidental direct mutation possible.
- The API does not encode ownership or nesting constraints; callers must balance start/end calls exactly.
- `toplevel()` depends on `file_scope` and `global_scope` globals being initialized.

## Test/Build Signals
- Compile checks ensure scope users see the expected function prototypes.
- Behavioral tests should verify balanced scope transitions through parser scenarios rather than direct header use.
