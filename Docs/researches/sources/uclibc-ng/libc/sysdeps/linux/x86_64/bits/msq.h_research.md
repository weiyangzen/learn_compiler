# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/msq.h

## Purpose

`bits/msq.h` defines x86_64 System V message queue structures and control constants.

## Important APIs and Data Structures

Visible declarations include macros `MSG_NOERROR`, `MSG_EXCEPT`, `msg_cbytes`, `MSG_STAT`, `MSG_INFO`, `types or tagged layouts msgqnum_t`, `msglen_t`, `msg`, `msqid_ds`, `ipc_perm`, `msginfo`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are bits/types.h`, `bits/wordsize.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the `msqid_ds`, `msginfo`, `message counts`, `sizes`, `and command constants visible to libc internals or applications; notable gates are _SYS_MSG_H`, `__USE_GNU`, `__WORDSIZE == 32`, `__USE_MISC`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `bits/types.h`, `bits/wordsize.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

IPC structures are shared with the kernel ABI; time, size, and padding mistakes break `msgctl` and large-message behavior.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
