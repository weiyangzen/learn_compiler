# Research: sources/sparse/ptrlist.h

## Purpose
`ptrlist.h` declares the generic pointer-list data structure and provides type-checking macros for list mutation and iteration.

## Important APIs/Data Structures
- `DECLARE_PTR_LIST(listname, type)` creates a block type with `nr`, `rm`, `prev`, `next`, and `LIST_NODE_NR` pointer slots.
- `struct ptr_list` is declared as the generic `void *` list.
- Public macros include `add_ptr_list`, `add_ptr_list_tag`, `pop_ptr_list`, `free_ptr_list`, `ptr_list_nth`, `ptr_list_to_array`, `FOR_EACH_PTR`, reverse traversal variants, `DELETE_CURRENT_PTR`, `REPLACE_CURRENT_PTR`, `MARK_CURRENT_DELETED`, `CURRENT_TAG`, and `TAG_CURRENT`.
- Implementation macros manage traversal state with generated local variable names.

## Control Flow
The header expands loop macros into circular block traversal. Mutation macros shift entries in the current block or split full blocks before insertion. Tagged traversal can mask low two bits from stored pointers.

## Dependencies
Includes `<stdlib.h>` and `<stdbool.h>`. It declares implementation functions provided by `ptrlist.c`.

## Integration Points
- All listed Sparse files use these macros for symbol, instruction, token-related, and scope lists.
- The macros provide lightweight type checking by comparing pointer slot types at compile time.

## Risks
- The macros require paired `FOR_EACH_PTR`/`END_FOR_EACH_PTR` usage; mismatched nesting can produce confusing compile or runtime behavior.
- Generated local names are based on the iterator variable, so reusing iterator names in nested loops is hazardous.
- `MARK_CURRENT_DELETED` stores `NULL`, which is skipped only when `rm` is set and traversal macros account for it.
- Low-bit pointer tags assume pointer alignment.

## Test/Build Signals
- Compilation is the first signal for macro type mismatches.
- Runtime tests should exercise nested iterations, deletion during iteration, insertion during iteration, and tag update/readback.
