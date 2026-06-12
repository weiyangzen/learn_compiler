# Research: sources/uclibc-ng/extra/config/list.h

## Purpose
This header provides the small intrusive doubly linked list API used by the Kconfig tools. It is copied from Linux-style list primitives and lets callers embed `struct list_head` nodes inside their own records rather than allocate separate list containers.

## Important APIs/Data Structures
The core data structure is `struct list_head { struct list_head *next`, `*prev; }. Important macros include container_of`, `list_entry`, `LIST_HEAD_INIT`, `LIST_HEAD`, `list_for_each_entry`, `and list_for_each_entry_safe. Inline helpers include list_empty`, `__list_add`, `list_add_tail`, `__list_del`, `and list_del; LIST_POISON1 and LIST_POISON2` mark deleted nodes.

## Control Flow
The file has no runtime dispatcher. Callers initialize a sentinel head, splice entries before the head with `list_add_tail`, iterate by recovering the enclosing object with `list_entry`, and remove nodes with `list_del`.

## Dependencies
It depends on GNU C extensions: `typeof`, statement expressions in `container_of`, and the caller having `size_t` visible. It does not include standard headers itself.

## Integration Points
`mconf.c` uses this API for subtitle trails and search jump-key lists. `menu.c` uses `struct list_head` for search relation jump keys returned through `get_symbol_str` and `get_relations_str`.

## Risks
The macros assume valid list initialization and embedded members. Calling `list_for_each_entry` on an uninitialized or corrupted head can dereference invalid memory. `list_del` poisons entries, so reusing a deleted node requires reinitialization.

## Test/Build Signals
Successful compilation of the Kconfig tools is the main signal because this is header-only. Runtime coverage comes from menu search and subtitle navigation paths that add, iterate, and remove list entries.
