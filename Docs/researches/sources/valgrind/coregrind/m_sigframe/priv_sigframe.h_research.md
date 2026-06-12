# Research: sources/valgrind/coregrind/m_sigframe/priv_sigframe.h

## Purpose
This module-local header declares shared signal-frame helper functionality used by architecture/OS-specific signal frame implementations. It currently exposes stack-extension support for signal delivery.

## Important APIs and Data Structures
The header includes core types and `ThreadState`, then declares `ML_(sf_maybe_extend_stack)(const ThreadState *tst, Addr addr, SizeT size, UInt flags)`. The function is implemented in `sigframe-common.c`, not in this header.

## Control Flow
There is no executable flow here. Signal-frame creation code calls `ML_(sf_maybe_extend_stack)` before writing a synthetic frame at a target stack address. A false return means the stack could not be made safe for the frame and frame creation should stop.

## Dependencies
The header depends on `pub_core_basics.h` for `Bool`, `Addr`, `SizeT`, and `UInt`, and on `pub_core_threadstate.h` for `ThreadState`.

## Integration Points
Architecture-specific files such as `sigframe-amd64-darwin.c` include this header and use `ML_(sf_maybe_extend_stack)` while constructing signal frames. The helper integrates signal delivery with stack growth/validation logic in the common signal-frame module.

## Risks
The helper is part of signal delivery's safety boundary. If callers skip it or pass the wrong address/size/flags, Valgrind may write signal frames onto inaccessible or incorrectly extended client stack memory. Because it is private, changes must be synchronized with all architecture-specific signal-frame implementations.

## Test and Build Signals
Build signals include successful inclusion by all `m_sigframe` platform files and a matching definition in `sigframe-common.c`. Runtime signals include correct signal delivery on normal stacks and alternate stacks, graceful handling of stack extension failure, and no invalid writes when synthetic frames are created.
