# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/queue.h

## Purpose
- Provides BSD-style intrusive queue macros for singly linked lists, tail queues, lists, tail queues, and circular queues.

## Important APIs/Data Structures
- Defines `SLIST_*`, `STAILQ_*`, `LIST_*`, `TAILQ_*`, `CIRCLEQ_*`, and a small `struct quehead` compatibility type.

## Control Flow
- All operations are macro-expanded pointer manipulations; removals and insertions update embedded link fields supplied by the caller.

## Dependencies
- Depends on C pointer layout and GNU `__typeof`/offset behavior for some reverse/last helpers.

## Integration Points
- Used by IRQ pending actions and as the base queue vocabulary for LEON bare-kernel structures.

## Risks
- Intrusive list macros do not validate membership; double removal or wrong field names corrupt caller-owned structures.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
