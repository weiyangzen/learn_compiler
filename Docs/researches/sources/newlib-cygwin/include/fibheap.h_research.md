# Research: sources/newlib-cygwin/include/fibheap.h

## Purpose
Declares a generic Fibonacci heap implementation used by GCC/libiberty-style code for priority-queue workloads with efficient amortized insert, union, and decrease-key behavior.

## Important APIs/Data Structures
`fibheapkey_t` is a `long` priority key. `fibheap_t` points to a heap with node count, minimum node, and root list. `fibnode_t` stores parent/child/sibling links, key, payload `data`, degree, and mark bit. Public operations include `fibheap_new`, `fibheap_insert`, `fibheap_empty`, `fibheap_min_key`, key/data replacement, `fibheap_extract_min`, `fibheap_min`, node deletion, heap deletion, and heap union.

## Control Flow
The header declares operations only. The expected algorithmic flow is client insertion of `(key,data)` nodes, optional key/data updates through retained node handles, repeated minimum lookup/extraction, and final heap destruction or union.

## Dependencies
Includes `ansidecl.h` and uses `size_t`; it exposes C linkage for C++ consumers.

## Integration Points
Integrated by compiler analyses or graph algorithms needing priority queues. Callers store opaque payload pointers and retain `fibnode_t` handles when they need decrease-key/delete operations.

## Risks
Node handles become invalid after extraction/deletion. The key type is signed `long`, so range assumptions vary by host. Ownership of payload data is not encoded by the API.

## Test/Build Signals
Signals include compile tests for C/C++ inclusion, unit tests for insert/min/extract ordering, decrease-key behavior, union behavior, empty-heap handling, and leak checks around heap/node deletion.
