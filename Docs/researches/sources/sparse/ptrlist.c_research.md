# Research: sources/sparse/ptrlist.c

## Purpose
`ptrlist.c` implements Sparse's generic circular block-based pointer-list storage. It supports append, traversal helpers, deletion, replacement, packing, copying, concatenation, tagging, and list cleanup.

## Important APIs/Data Structures
- Uses `struct ptr_list` declared by `ptrlist.h`, a circular doubly linked list of fixed-size blocks with `nr` live slots and `rm` marked-deleted slots.
- Public functions include `ptr_list_size()`, `ptr_list_empty()`, `ptr_list_multiple()`, `first_ptr_list()`, `last_ptr_list()`, `ptr_list_nth_entry()`, `linearize_ptr_list()`, `pack_ptr_list()`, `split_ptr_list_head()`, `__add_ptr_list()`, `__add_ptr_list_tag()`, `lookup_ptr_list_entry()`, `delete_ptr_list_entry()`, `replace_ptr_list_entry()`, `undo_ptr_list_last()`, `delete_ptr_list_last()`, `concat_ptr_list()`, `copy_ptr_list()`, and `__free_ptr_list()`.

## Control Flow
Most functions iterate circularly from the head until they return to it. Append allocates a new block when the tail is full. Deletion during macro iteration shifts entries and then optionally packs empty blocks. Copying appends source block contents to the destination while freeing source blocks. Packing removes zero-length blocks and resets the head if needed.

## Dependencies
Includes `ptrlist.h`, `allocate.h`, and `compat.h`, plus standard headers. Allocation is provided through the local allocator macros.

## Integration Points
- Used pervasively by parser, scope, IR, preprocessor, and checker list macros.
- `scope.c` deletes symbols from scope lists through `delete_ptr_list_entry()`.
- `scheck.c`, `parse.c`, and `optimize.c` iterate lists with `FOR_EACH_PTR`.

## Risks
- `NULL` has special iteration meaning and cannot be stored as a normal list element for APIs that use `PREPARE/NEXT`.
- Tagged pointers reserve low two bits and require pointer alignment.
- Copying frees source list blocks, so callers must treat `copy_ptr_list()` as destructive for `src`.
- Marked deletion relies on `rm` and traversal macros skipping null entries; forgetting to pack can leave surprising block state.

## Test/Build Signals
- Unit tests should cover empty lists, multi-block append, delete/replace while iterating, tag preservation, reverse traversal, packing all entries, and destructive copy.
- Assertions in tagged append catch unaligned pointers or invalid tags during debug builds.
