# Research: sources/musl/include/stropts.h

## Purpose
Declares STREAMS compatibility ioctl data structures and constants. The file has 139 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `bandinfo`, `strbuf`, `strpeek`, `strfdinsert`, `strioctl`, `strrecvfd`, `str_mlist`, `str_list`. Function declarations include `isastream`, `ioctl`. Representative object-like macros/constants include `FMNAMESZ`, `FLUSHR`, `FLUSHW`, `FLUSHRW`, `FLUSHBAND`, `S_INPUT`, `S_HIPRI`, `S_OUTPUT`, `S_MSG`, `S_ERROR`, `S_HANGUP`, `S_RDNORM`, `S_WRNORM`, `S_RDBAND`, `S_WRBAND`, `S_BANDURG`, `RS_HIPRI`, `RNORM`, `RMSGD`, `RMSGN`, plus 8 more. Function-like macros include `I_NREAD`, `I_PUSH`, `I_POP`, `I_LOOK`, `I_FLUSH`, `I_SRDOPT`, `I_GRDOPT`, `I_STR`, `I_SETSIG`, `I_GETSIG`, `I_FIND`, `I_LINK`, `I_UNLINK`, `I_PEEK`, `I_FDINSERT`, `I_SENDFD`, plus 14 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Conditional surfaces depend on `__cplusplus`.

## Integration Points
Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/stropts.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
