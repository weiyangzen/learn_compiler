# Research: sources/newlib-cygwin/newlib/libc/posix/wordexp2.h

## Purpose
Defines the private allocation layout used by `wordexp` and `wordfree` to keep word storage associated with the public `we_wordv` pointer.

## Important APIs/Data Structures
`struct ewords_entry`, `ext_wordv_t`, `SLIST_HEAD`, and `WE_WORDV_TO_EXT_WORDV`.

## Control Flow
The header embeds a singly-linked list of storage blocks before the flexible public word vector and uses `offsetof` pointer arithmetic to recover the owner structure from `we_wordv`.

## Dependencies
Requires `sys/queue.h` and `offsetof` to be included by users before this private header.

## Integration Points
Shared only by `wordexp.c` and `wordfree.c`; it is the contract that lets `wordfree` release all accumulated expansion blocks.

## Risks
The macro relies on `we_wordv` pointing exactly to the embedded member. Any allocation layout change in `wordexp.c` must be synchronized here and in `wordfree.c`.

## Test/Build Signals
Build signal is successful compilation of wordexp sources. Tests should stress append/reuse cases because they exercise repeated recovery of `ext_wordv_t`.
