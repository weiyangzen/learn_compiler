# Research: sources/yasm/libyasm/hamt.h

## Purpose

`hamt.h` declares the opaque Hash Array Mapped Trie API used for string-keyed lookup tables in libyasm.

## Important APIs/Data Structures

- `HAMT` and `HAMTEntry` are opaque handles.
- `HAMT_create()` selects case-sensitive or case-insensitive behavior and records a non-returning internal-error callback.
- `HAMT_destroy()` deletes all associated data through a caller-provided destructor.
- `HAMT_insert()` handles new insertion, duplicate rejection, or duplicate replacement based on `*replace`.
- `HAMT_search()` returns associated data for a key.
- `HAMT_traverse()` calls a callback for every stored data item.
- `HAMT_first()`, `HAMT_next()`, and `HAMTEntry_get_data()` provide explicit entry iteration.

## Control Flow

Callers create a table, insert key/data pairs while providing replacement policy and a destructor, then search or traverse as needed. On duplicate insert, `*replace == 0` keeps old data and deletes incoming data; `*replace == 1` deletes old data and stores incoming data. Destruction delegates data cleanup to the same style of caller-owned destructor.

## Dependencies

The header relies only on export decoration and standard function pointer types. The implementation behind it uses queue and allocation utilities, but those are intentionally hidden.

## Integration Points

Consumers use this API for symbol, keyword, or module registries where keys are strings and payload ownership belongs to the table. The entry iteration API supports ordered walks without exposing trie internals.

## Risks

- Keys are declared dependent in the implementation, so this API should be used with stable key strings.
- Data ownership transfers into the HAMT at insertion except in duplicate keep-old mode, where incoming data is deleted by the table.
- The internal-error callback must not return if pointer-tagging or structural invariants fail.

## Test/Build Signals

Behavioral signals should include duplicate insertion paths, destructor calls, traversal early-stop return values, case-insensitive mode, and empty-table iteration. Build signals are straightforward because internals are opaque.
