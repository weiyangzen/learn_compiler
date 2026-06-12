# Research: sources/newlib-cygwin/newlib/libc/stdlib/mallinfor.c

## Purpose

`mallinfor.c` selects the reentrant mallinfo implementation from the shared malloc source.

## Important APIs/Data Structures

- The generated API is the allocator information function selected by `DEFINE_MALLINFO`, typically `_mallinfo_r`.

## Control Flow

The file defines `DEFINE_MALLINFO` and includes `_mallocr.c`; all executable control flow lives in the included allocator body.

## Dependencies

`_mallocr.c` supplies the heap traversal and `struct mallinfo` accounting logic.

## Integration Points

The public/non-reentrant statistics wrappers obtain heap accounting from the object emitted by this selector. It participates in the split-object allocator build pattern.

## Risks

- Macro-selection mistakes can emit no function or the wrong allocator entry point.
- Heap accounting semantics must remain synchronized with the allocator core's chunk layout.

## Test/Build Signals

Link checks should confirm the expected mallinfo reentrant symbol exists once. Runtime tests should compare allocation/free activity against reported arena and block counters.
