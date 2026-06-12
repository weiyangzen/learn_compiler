# Research: sources/uclibc-ng/libc/sysdeps/linux/kvx/swapcontext.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/kvx/swapcontext.S` combines saving the current KVX context with restoring another context for the `kvx` Linux uClibc port. The file has 63 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `ENTRY(swapcontext). The file directly includes or imports #include <sysdep.h>`, `#include "ucontext_i.h"`.

## Control Flow

Execution first writes the outgoing context as `getcontext` would, then loads the incoming context as `setcontext` would.

## Dependencies

Direct dependencies are `#include <sysdep.h>`, `#include "ucontext_i.h". It also depends on the kvx Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of kvx` register names and calling conventions.

## Integration Points

This source is selected by the `kvx` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

Jump-buffer or context layout drift can silently corrupt saved registers, stack pointers, signal masks, or unwind behavior.

## Test and Build Signals

Build signal: configure uClibc for `kvx` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked.
