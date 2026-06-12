# Research: sources/newlib-cygwin/winsup/cygwin/DevDocs/how-fhandlers-work.txt

## Purpose
This developer note explains Cygwin fhandlers, the polymorphic layer that turns disparate Win32 objects and services into Unix-like file descriptors supporting operations such as open, read, write, close, ioctl, fork, and exec.

## Important APIs/Data Structures
The main abstractions are the `fhandler` base class, derived fhandler classes for devices/sockets/console/clipboard/etc., `cygheap->fdtab`, and virtual methods such as `lseek`. The example mentions `sigframe thisframe(mainthread)` in `_lseek`.

## Control Flow
Opening a resource assigns an fd with a pointer to the concrete fhandler. System calls first validate generic arguments and fd state through `fdtab`, then call the relevant virtual method without needing to understand the underlying Win32 object type. Fhandlers that rely on non-inheritable Win32 objects must implement fork/exec fixup behavior.

## Dependencies
The design depends on the cygheap fd table, Win32 resource-specific APIs, Cygwin signal framing, and fork/exec inheritance/fixup mechanisms.

## Integration Points
All file-descriptor-oriented syscalls route through fhandlers. The note references `../doc/fhandler-tut.txt` for adding new handlers and ties allocation rules to cygheap inheritance.

## Risks
Using ordinary `new/delete` or `malloc/free` inside fhandlers is dangerous because fhandler memory is copied through exec via cygheap, while ordinary heap allocations are not. Non-inheritable Windows resources require explicit fixups after fork.

## Test/Build Signals
Runtime signals include ordinary fd syscalls against different fhandler types, fork/exec with open descriptors, and failures like crashes after exec from incorrectly allocated fhandler-owned memory.
