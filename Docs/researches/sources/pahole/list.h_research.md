# Research: sources/pahole/list.h

## Purpose
`list.h` provides Linux-kernel-style intrusive doubly linked lists and hash lists for user-space pahole code. It supplies the macros and inline helpers used throughout the DWARF type model for ordered tags, members, functions, and hash buckets.

## Important APIs/Data Structures
- `struct list_head` implements circular doubly linked lists.
- Core list helpers include initialization, add, add-tail, delete, delete-init, replace, move, splice, empty checks, and typed iteration macros.
- `container_of()`, `list_entry()`, `list_first_entry()`, and `list_next_entry()` recover containing objects.
- Safe iteration variants support deletion while walking.
- `struct hlist_head` and `struct hlist_node` implement singly headed hash lists with back-pointer deletion.
- hlist helpers provide initialization, add, delete, empty/unhashed checks, and typed iteration macros.

## Control Flow
All operations are inline pointer manipulations. Standard lists are circular with the head as sentinel; hlist buckets use `NULL` termination and `pprev` to allow O(1) removal without a full previous pointer in the head.

## Dependencies
The file includes `<stddef.h>` for `offsetof`. It relies on GNU C `typeof` in `container_of()` and typed iteration macros.

## Integration Points
`dwarves_reorganize.c`, `dwarves_fprintf.c`, and many model macros operate on `list_head` embedded in tags and members. This header is therefore a foundational compatibility layer for code originally patterned after Linux kernel data structures.

## Risks
Incorrect initialization or deleting an unlinked node can corrupt memory. Poison values help catch use-after-delete but are not safe recovery mechanisms. The macros evaluate some arguments multiple times and require cursor variables of the correct type. The header is GNU C oriented rather than strictly ISO C.

## Test/Build Signals
Build requires a compiler supporting statement expressions/`typeof`. Tests should cover add/delete/splice/move order, safe deletion during iteration, reverse iteration, and hlist add/delete behavior.
